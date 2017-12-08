PropertyWebBuilder supports importing listing from other sources.  One group of sources to import from are third party websites.  I've implemented the functionality for this in a gem which needs to be imported and mounted.  

If you are creating a new website from the heroku project it will just work.

If you are not using my heroku project then you have to go through some extra steps to enable that functionality:

1)  Add property_web_scraper with this line in your gemfile:

`gem 'property_web_scraper', github: 'RealEstateWebTools/property_web_scraper'`

2) Mount it at /io by adding this to your routes.rb:

`mount PropertyWebScraper::Engine => '/io/'`

3) Copy the migrations:

`rails property_web_scraper:install:migrations`

4) Migrate:

`rails db:migrate`

5) Seed the database

`rails property_web_scraper:db:seed`

6) Add this line to your config/initializers/assets.rb file:

`Rails.application.config.assets.precompile += %w( pwb/themes/default.css )`

