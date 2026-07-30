# Pombo Correio

## Overview

Pombo Correio is a wrapper around Selenium and Selenium Wire for driving Firefox from Python. It manages a browser session, finds and interacts with page elements by CSS selector or XPath, tracks tabs, loads extensions, and captures screenshots. Each action fires an event, so a caller can register handlers to observe scraping or automation progress.

## Features

- **Browser session management**: start and stop a Firefox session with a context manager.
- **Event handling**: register handlers for events such as opening a URL, clicking an element, or switching tabs.
- **Element interaction**: find, click, send keys to, and submit elements by CSS selector or XPath.
- **Extension management**: load Firefox extensions from a folder, including default ad-blocker and cookie-consent extensions.
- **Headless mode**: run Firefox without a visible window, for CI pipelines.
- **Screenshot capture**: save a screenshot of the current browser view.

## Install

```bash
pip install selenium selenium-wire
```

Also install `geckodriver` from the [official releases page](https://github.com/mozilla/geckodriver/releases). If you do not provide a `geckodriver` path, Pombo Correio uses the system Firefox install if one is available.

## Usage

This example uses the `FirefoxBrowser` class to open the [Inspirobot](https://inspirobot.me/) website, generate an image, and retrieve its URL.

```python
from pombo_correio import FirefoxBrowser

class Inspirobot(FirefoxBrowser):
    def __init__(self, geckodriver=None, headless=True):
        super().__init__(geckodriver, headless, "https://inspirobot.me/")

    def generate(self):
        self.goto_url(self.homepage)
        self.find_and_click_xpath("/html/body/div[2]/div[1]/div[1]/div[2]/div")
        picture = self.wait_for_css_selector(".generated-image")
        return self.get_element_attribute(picture, "src")

geckodriver = "path/to/geckodriver"  # optional, set to None to use system Firefox
# https://github.com/mozilla/geckodriver/releases

# Using context manager
with Inspirobot(geckodriver=geckodriver) as bot:
    url = bot.generate()
    print(url)
```

The `Inspirobot` class extends `FirefoxBrowser` and adds a `generate()` method. The context manager opens the session on enter and closes it on exit. `generate()` navigates to the homepage, clicks the button that starts image generation, waits for the generated image to appear, and reads its `src` attribute.

Running the script prints a URL like this:

```
https://generated.inspirobot.me/a/1Derv5MQe0.jpg
```

## Related projects

- [OVOSHatchery/ovos-PHAL-plugin-slave-browser](https://github.com/OVOSHatchery/ovos-PHAL-plugin-slave-browser) — a Firefox browser service for Mycroft/OVOS that exposes browser control over the OVOS message bus, an earlier approach to the same problem.

## Acknowledgements

- [Selenium](https://www.selenium.dev/)
- [Selenium Wire](https://github.com/wkeeling/selenium-wire)

## License

Apache License 2.0. See [LICENSE](LICENSE).
