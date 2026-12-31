---
layout: post
title: "Remove GPS and author metadata from Rails uploads before you store them"
author: Yaroslav Shmarov
tags: ruby-on-rails active-storage privacy security
---

A photo from a phone can carry the GPS location where it was taken and the model of the phone. A PDF can carry the name of its author and its earlier versions. On a whistleblowing channel, that is enough to identify a reporter who wants to stay anonymous.

In [EthicsPortal](https://ethicsportal.eu), every file attached to a report loses this metadata before it is stored. Reports accept only the formats the gem supports, so no file type passes through unchanged. I extracted the code into [active_storage_metadata_stripper](https://github.com/yshmarov/active_storage_metadata_stripper). It is on RubyGems, MIT licensed, for Rails 7.2 to 8.x.

**In short:**

- Images: GPS, camera and other EXIF, IPTC and XMP data.
- PDFs: author, creator, producer, and the earlier revisions of the file.
- Audio and video: ID3 tags and location tags.
- It runs after validation and before the record saves.
- After each rewrite, it checks the result. If the check fails, the upload fails.

## 1. Install

```sh
bundle add active_storage_metadata_stripper
brew install vips exiftool qpdf
```

On Linux, you need libvips **8.15 or later**. On Ubuntu versions with a recent enough libvips, the packages are `libvips-tools`, `libimage-exiftool-perl` and `qpdf`. ExifTool handles audio, video and PDFs. qpdf rewrites PDFs.

## 2. Choose the attachments

```ruby
class Submission < ApplicationRecord
  has_many_attached :documents
  strips_file_metadata :documents
end
```

That is all for normal form uploads. The gem runs after your validations pass and before the record saves. Rails then calculates the blob's checksum, size and content type again from the new bytes.

If the gem cannot strip a supported file, the record gets an error on `:base` and does not save. You can change the message under `errors.messages.metadata_stripping_failed` in your locale files.

## 3. Supported formats

| Format | How |
| --- | --- |
| JPEG, PNG, GIF, WebP, AVIF | libvips writes a new image without metadata, then the gem checks the dimensions and that no EXIF, IPTC or XMP fields remain. |
| PDF | ExifTool removes the metadata, qpdf rewrites the file without earlier revisions, then the gem checks the revision count and the metadata. |
| MP3, M4A, MP4, MOV | ExifTool removes the metadata, then the gem checks ID3 and QuickTime location tags. |

Other formats pass through unchanged. Use your own validation to accept only the types you want. `ActiveStorageMetadataStripper.supported_content_types` lists the supported MIME types.

## 4. Files that do not come from a form

`strips_file_metadata` works only on files that arrive through a form. If your code attaches a file with `attach(io: ...)`, for example from an email or an import, the gem does not strip it, and there is no error. Strip a local copy before you attach it.

This is how an Action Mailbox can prepare one email attachment:

```ruby
def upload_for(part)
  tempfile = Tempfile.new("email-attachment", binmode: true)
  tempfile.write(part.decoded)
  tempfile.flush

  ActiveStorageMetadataStripper.strip!(tempfile.path, part.mime_type)
  tempfile.rewind
  { io: tempfile, filename: part.filename, content_type: part.mime_type }
rescue ActiveStorageMetadataStripper::Error
  tempfile.close!
  nil
end
```

Then attach the result with `report.files.attach(upload)`. `strip!` rewrites the file in place. If it fails, it raises `ActiveStorageMetadataStripper::Error` and does not change the file. Here the attachment is dropped. Your app can also keep it and flag it.

## 5. Direct uploads

With direct uploads, the browser sends the file to your storage before the model hook runs. So the original file, with its metadata, is already stored. If the metadata must never reach storage, send uploads through your Rails server.

## Gotchas

- **ExifTool keeps the old PDF metadata in the file.** It adds a new revision to the end of the file. The old metadata stays inside, and anyone can recover it by removing the last revision. So the gem runs qpdf to write a new file with one revision. Then it counts the revisions to check.
- **Detect the type from the bytes.** A JPEG uploaded as `application/octet-stream` is still a JPEG, and Active Storage stores it as `image/jpeg`. The gem uses Marcel to detect the type from the content. The declared type is only a fallback.
- **Choose the libvips loader yourself.** `Vips::Image.new_from_file` lets libvips choose a loader from the bytes, and some loaders were not built for untrusted input. The gem calls the loader for each type by name: `jpegload`, `pngload`, `webpload`, `gifload`, `heifload`.
- **Check the dimensions before you decode.** A small file can describe a huge image. The gem refuses images over 10,000 pixels on either side before libvips decodes the pixels. You can change the limit with `max_image_dimension`.
- **Test with a real request.** In a model test, a file from `Rack::Test::UploadedFile` is not a form upload, so the gem skips it. Send the file through a controller or integration test instead.
- **Verify the result.** Tools can fail without an error. The gem opens the new file again and checks it. For images, the dimensions must match and no metadata fields may remain. For other files, ExifTool must find none of the privacy tags.
- **Animated images.** An animated GIF or WebP keeps only its first frame.
- **Visible content stays.** The gem removes hidden metadata. A name in the text of a document, a face in a photo or a logo on a screen stays where it is.

## Links

- GitHub: [yshmarov/active_storage_metadata_stripper](https://github.com/yshmarov/active_storage_metadata_stripper)
- RubyGems: [active_storage_metadata_stripper](https://rubygems.org/gems/active_storage_metadata_stripper)

Two more posts on the same upload pipeline: [scan uploads for malware with ClamAV](/active-storage-clamav-kamal) and [decide who may download a file](/active-storage-authorization).
