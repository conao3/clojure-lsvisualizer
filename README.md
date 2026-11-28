<p align="center"><img src="docs/assets/banner.png" alt="lsvisualizer: Planned visualizer for Language Server Protocol messages, with only a stub so far" width="880"></p>

<p align="center"><strong>Planned visualizer for Language Server Protocol messages, with only a stub so far</strong></p>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/clojure-lsvisualizer" alt="License"></a> <a href="https://github.com/conao3/clojure-lsvisualizer/stargazers"><img src="https://img.shields.io/github/stars/conao3/clojure-lsvisualizer?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#installation">Install</a> | <a href="#usage">Usage</a> | <a href="#development">Development</a> | <a href="#license">License</a></p>

<h1>lsvisualizer</h1>

A Clojure tool for visualizing Language Server Protocol (LSP) interactions and data.

## Requirements

- Clojure 1.12.0 or later

## Installation

Clone the repository:

```bash
git clone https://github.com/conao3/clojure-lsvisualizer.git
cd clojure-lsvisualizer
```

## Usage

Run the application:

```bash
clojure -M -m lsvisualizer.core
```

## Development

Start a REPL with development dependencies:

```bash
clojure -M:dev
```

Run tests using Kaocha:

```bash
clojure -M:test
```

## License

This project is open source.
