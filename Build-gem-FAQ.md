This is a short FAQ guide about gem build process

# Run tests
`rake test`

# Build gem
`gem build unique_validation_inspector.gemspec`

# Install local gem
`gem install unique_validation_inspector-0.x.x.gem`

# Push gem to **rubygems.org**
`gem push unique_validation_inspector-0.x.x.gem`

Do not forget to update **version.rb** and **CHANGELOG.md** files before release. 