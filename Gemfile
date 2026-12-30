source "https://rubygems.org"
gem "jekyll", "~> 4.4"
# The released EventMachine 1.2.7 uses an API removed in Ruby 4.1 (upstream #1032).
gem "eventmachine", github: "eventmachine/eventmachine", ref: "e4f55083c576148e97c50cfdb6714b32eff224f6"
gem "minima", git: "https://github.com/jekyll/minima"
group :jekyll_plugins do
  gem "jekyll-feed"
  gem 'jekyll-sitemap'
  gem 'jekyll-seo-tag'
  gem 'jekyll-pwa-plugin', "~> 2.2" # 5.1.5 crashes on sites with posts (lavas-project/jekyll-pwa#39); https://github.com/lavas-project/jekyll-pwa
  gem 'jekyll-tagging'
  gem 'jekyll-tagging-related_posts'
  gem 'jekyll-target-blank'
  gem 'jekyll-postfiles'
  gem 'jekyll-og-image', "~> 3.0.0" # the gem version is part of each image's digest, so any bump regenerates all 350+ committed images
end

group :test do
  gem 'rake'
  gem 'nokogiri'
end

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :windows, :jruby do
  gem "tzinfo", ">= 1.2"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1.1", platforms: :windows

gem "webrick", "~> 1.9"
