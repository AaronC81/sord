source "https://rubygems.org"

# Specify your gem's dependencies in sord.gemspec
gemspec

# Not in gemspec so it doesn't get distributed or depended on by the built gem.
# Used by resolver tests, to ensure Sord can import bundled RBIs from gems.
gem 'resolver-test', path: 'spec/resolver-test-gem'

# https://github.com/AaronC81/parlour/pull/156
gem 'parlour', github: 'apiology/parlour', branch: 'parse-stacked-overload-sigs-upstream'

# https://github.com/lsegal/yard/pull/1749
gem 'yard', github: 'apiology/yard', branch: 'read-inline-rbs-comments'
