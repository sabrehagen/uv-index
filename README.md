# uv-index

Terminal-based live UV radiation index chart for Australian cities, rendered directly in your terminal with 24-bit truecolor and Unicode Braille using [ARPANSA](https://www.arpansa.gov.au/our-services/monitoring/ultraviolet-radiation-monitoring/ultraviolet-radiation-index) monitoring data.

![uv-index terminal screenshot](https://gist.githubusercontent.com/sabrehagen/24216f22d632c6d0a934e52bbd28cb75/raw/uv-index.png)

## Features

- Displays both the dashed **Calculated UV level** (clear-sky model) and solid **Measured UV level** across the day (`06:00`–`20:00`)
- Uses ARPANSA's UV category bands (**Low**, **Moderate**, **High**, **Very High**, **Extreme**) and **CURRENT UV INDEX** badge
- Supports all 13 Australian ARPANSA monitoring sites (defaults to Sydney)
- Zero external dependencies — Python 3 standard library only

## Usage

```sh
# Sydney (default)
./uv-index

# Choose another Australian city
./uv-index melbourne
./uv-index gold coast
./uv-index perth

# List available cities
./uv-index --list
```

## Available Cities

Adelaide, Alice Springs, Brisbane, Canberra, Darwin, Emerald, Gold Coast, Kingston, Melbourne, Newcastle, Perth, Sydney, Townsville.

## Install

```sh
curl --location https://raw.githubusercontent.com/sabrehagen/uv-index/master/uv-index --output ~/.local/bin/uv-index
chmod +x ~/.local/bin/uv-index
```

## Requirements

- Python 3.9+
- A terminal with 24-bit truecolor and Unicode Braille support
