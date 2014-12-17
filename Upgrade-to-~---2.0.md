1. Fix any deprecations which are all changes in aliased methods, the deprecation warning will inform you about what to do.

2. Switch to `gem 'wisper', '2.0.0.rc1'`.

3. The Wisper rspec matchers and stubs have been moved in to a [separate gem](https://github.com/krisleech/wisper-rspec), just add `gem 'wisper-rpsec'` to Gemfile.

4. `bundle update`.

5. Run tests and report any Wisper related errors.