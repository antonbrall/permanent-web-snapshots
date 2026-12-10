source "https://rubygems.org"

# Static site generator. Run locally with `bundle exec jekyll serve -w`.
gem "jekyll", "~> 4.4"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
end

# Not a default gem since Ruby 3.4, but Liquid (used by Jekyll) still needs it.
gem "bigdecimal"

# Used by _plugins/extract_snapshot_metadata.rb to read snapshot titles/sources.
gem "nokogiri", "~> 1.18"

# Windows and JRuby do not include zoneinfo files.
platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
