pydoctor-theme
===

<p align="center">
	<img width="300" src="./.github/images/logo.png">
</p>

[![Standard Readme Style](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)

Pydoctor Theme I use with all my Python projects.

## Features

- Support dark theme (via prefers-color-scheme media query)
- Add orange navbar
- Refine layout spacing

## Usage with pydoctor

1. Add this repo as submodule
   ```
   git submodule add https://github.com/timo-reymann/pydoctor-theme.git
   ```
2. In order to use it adjust your pydoctor configuration:
    ```ini
    theme        = "base"
    template-dir = "pydoctor-theme"
    ```

## License
This project is licensed under the terms of the [LICENSE](./LICENSE) file.
