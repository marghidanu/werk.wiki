## macOS

Werk is available for macOS via Homebrew:

```
brew tap marghidanu/werk
brew install werk
```

## Building from source

Ensure you have Crystal installed on your machine; installation instructions are available [here](https://crystal-lang.org/install/). Once you have Crystal up and running, you can start by cloning the Werk repository:

```
git clone https://github.com/marghidanu/werk.git
```

Change into the directory and build the application using the following commands:

```
cd werk
shards install
shards build --release --no-debug --progress
```

The application should be available under the "bin/" directory. Feel free to copy it somewhere in your path.

```
sudo cp bin/werk /usr/local/bin
```

That's it!