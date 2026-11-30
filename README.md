<p align="center">
  <img
      src="https://pub-2f7904268e01455e8aa89749922003b0.r2.dev/images/logaru-logo.webp"
      alt="Logaru logo"
      width="100%"
    />
</p>

<h1 align="center">Logaru</h1>

<p align="center">
  A Ruby logging library for applications and scripts.
</p>

<p align="center">
  <a href="https://rubygems.org/gems/logaru"><img src="https://img.shields.io/gem/v/logaru" alt="RubyGems version" /></a>
  <img src="https://img.shields.io/badge/Ruby-3.3%2B-CC342D?logo=ruby" alt="Ruby 3.3 and newer" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
  <a href="https://github.com/rupasoftware/logaru/actions/workflows/ci.yml"><img src="https://github.com/rupasoftware/logaru/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
</p>

<p align="center">
  <strong>Made in Brazil.</strong>
</p>

---

## Overview

Logaru filters messages by severity and writes them to standard output, a file, or a stream you supply. Each logger accepts its own formatting pattern. A logger can be shared between threads, and writes to its output are serialized. Logaru requires Ruby 3.3 or newer and has no runtime gem dependencies.

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Documentation](#documentation)
- [Development](#development)
- [Releasing](#releasing)
- [License](#license)

---

## Installation

Add Logaru to your application's `Gemfile` and run `bundle install`.

```ruby
gem "logaru"
```

For local scripts outside a Bundler project, install the gem directly.

```sh
gem install logaru
```

---

## Usage

Create a logger and set the minimum severity you want to record. The default destination is standard output.

```ruby
require "logaru"

logger = Logaru::Logger.new(level: :info)
logger.debug("Loading application settings") # Filtered out at :info.
logger.info("Application started", progname: "web")
logger.error("Could not connect to the database", progname: "web")
```

Logaru supports `debug`, `info`, `warn`, `error`, `fatal`, and `unknown`. Use `logger.log(severity, message, progname: ...)` when the severity comes from a variable. `Logaru::VERSION` exposes the installed version, and `Logaru.root` returns the absolute path to the gem root.

### Write to a file

Pass a path to `file:` to append entries. Logaru creates missing parent directories the first time it opens the file. Use `logger.output` to inspect the configured destination or `logger.device` to access the underlying output, which opens the file if needed.

```ruby
require "logaru"

logger = Logaru::Logger.new(file: "log/application.log")

begin
  logger.info("Application started")
ensure
  logger.close
end
```

Logaru reopens the path on the next write after `close`. To rotate logs externally, close the logger, rotate the file with your tooling, and resume logging. Streams you pass to `file:` remain your responsibility to close. [File lifecycle](docs/ARCHITECTURE.md#log-file-lifecycle)

### Customize the format

The default formatter includes the timestamp, optional program name, severity, and message. A block can customize that format for one logger.

```ruby
require "logaru"

logger = Logaru::Logger.new(level: :info) do |severity, datetime, progname, message|
  level = Logaru::Level.name_for(severity).upcase
  "[#{datetime}] #{progname || "app"} #{level} #{message}\n"
end

logger.info("Job completed", progname: "worker")
```

You can also pass a callable through `pattern:`. To share a formatter between loggers, create a `Logaru::Formatter` and pass it as `formatter:`. Each pattern must accept `severity`, `datetime`, `progname`, and `message` in that order. A variadic callable can accept all four. Use one formatting mechanism per logger.

---

## Configuration

| Option | Default | Accepted values and behavior |
|---|---|---|
| `level:` | `:debug` | A `Logaru::Level` constant, a level name, or a symbol. Entries below this level are filtered before formatting. |
| `file:` | Standard output | A path as a string or `Pathname`, or a writable object such as `File` or `StringIO`. |
| `sync:` | `true` | Use `false` to allow buffered writes for files that Logaru opens. |
| `pattern:` | Built-in pattern | A callable that accepts the four entry arguments. You can supply the pattern as a block. |
| `formatter:` | A formatter created for the logger | An object that responds to `format(severity, datetime, progname, message)`. |

Invalid options raise subclasses of `Logaru::Error`. Check for `InvalidLevelError`, `InvalidOutputError`, `InvalidPatternError`, or `InvalidFormatterError` when validating application configuration.

Logaru serializes writes to the same logger instance. Formatting runs outside the write lock, so any shared state used by a custom formatter needs its own synchronization. [Concurrency](docs/ARCHITECTURE.md#concurrency)

---

## Documentation

| Document | Covers |
|---|---|
| [Features](docs/FEATURES.md) | Severity filtering, output, formatting, and operational limits |
| [Architecture](docs/ARCHITECTURE.md) | Components, file lifecycle, concurrency, and the CI matrix |
| [Security](docs/SECURITY.md) | Untrusted input, sensitive log data, and private vulnerability reporting |
| [Changelog](CHANGELOG.md) | Release history |

---

## Development

From a local checkout, install the development dependencies with `bundle install`.

| Task | Command |
|---|---|
| Run all tests | `bundle exec rspec` |
| Run the linter | `bundle exec rubocop` |
| Run the default Rake checks | `bundle exec rake` |
| Build the gem with strict metadata checks | `gem build logaru.gemspec --strict` |

CI runs the tests, lint, and a strict gem build on Ubuntu with Ruby 3.3, 3.4, and 4.0. [CI workflow](.github/workflows/ci.yml)

---

## Releasing

Update `Logaru::VERSION` and the changelog, commit the changes, and push a version tag that matches the gem version with a `v` prefix. Replace `<tag>` with that version tag.

```text
git tag <tag>
git push origin <tag>
```

The release workflow runs the CI checks, verifies the tag, and publishes to RubyGems using Trusted Publishing. It then creates a GitHub release with the built gem attached. The RubyGems publisher must authorize the `rupasoftware/logaru` repository and the `.github/workflows/release.yml` workflow. [Release workflow](.github/workflows/release.yml)

---

## License

Logaru is released under the MIT License. [License and copyright notice](LICENSE)

---

<p align="center">
  <strong>Logaru</strong>
  <br />
  <sub>Ruby logging library · Maintained by <a href="https://github.com/rupasoftware">RUPA Software</a></sub>
</p>
