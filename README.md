# adopt-tapir

[![GitHub Workflow Status](https://img.shields.io/github/actions/workflow/status/clementi/adopt-tapir/go.yml?branch=main)](https://github.com/clementi/adopt-tapir/actions/workflows/go.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/clementi/adopt-tapir)](https://goreportcard.com/report/github.com/clementi/adopt-tapir)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/clementi/adopt-tapir)](https://github.com/clementi/adopt-tapir/releases)

This project is a command-line interface to [Adopt Tapir](https://adopt-tapir.softwaremill.com).

## Building

To build, clone this repo, and in the repo directory, do the following:

```sh
$ go build
```

This will produce an executable called `adopt-tapir`.

## Installation

### Using `go install`

```sh
go install github.com/clementi/adopt-tapir@latest
```

### Binaries

Binaries for Windows, Linux, macOS (arm64 and amd64), FreeBSD, NetBSD and OpenBSD are available on the [Releases](https://github.com/clementi/adopt-tapir-cli-go/releases) page.

## Usage

For command-line options, use the `--help` switch.

## Project layout

- `main.go`: CLI entrypoint that executes the app.
- `cli.go`: command and flag definitions via `urfave/cli`.
- `api.go`: payload building, option mapping, and download logic for starter zip generation.
- `Makefile`: helper targets for local build, run, clean, and cross-platform artifacts.
