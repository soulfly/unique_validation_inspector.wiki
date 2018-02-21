This is a short FAQ guide about gem build process

# Run tests
`rake test`

# Build gem
`gem build unique_validation_inspector.gemspec`

# Install local gem
`gem install unique_validation_inspector-0.x.x.gem`

# Push gem to **rubygems.org**
`gem push unique_validation_inspector-0.x.x.gem`

# Connect gem for real project to test
1. rm -rf gems/unique_validation_inspector-0.1.2
2. gem build unique_validation_inspector.gemspec
3. gem install ../unique_validation_inspector/unique_validation_inspector-0.1.3.gem
4. rvm gemset use quickblox
5. Update app Gemfile
6. bundle install