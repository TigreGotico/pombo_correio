# Usage

All names are in the `pombo_correio` package. The exceptions are in `pombo_correio.exceptions`.

## Create a browser

```python
FirefoxBrowser(geckodriver=None, headless=False, homepage="https://openvoiceos.org",
               debug=False, prefs_js=None, extensions_folder=None)
```

| Argument | Use |
| :--- | :--- |
| `geckodriver` | Path to the `geckodriver` binary |
| `headless` | Run Firefox with no visible window |
| `homepage` | URL that the session opens first |
| `debug` | Print each event and its data |
| `prefs_js` | Path to a `prefs.js` file with Firefox preferences |
| `extensions_folder` | Folder of Firefox extensions to load |

When `extensions_folder` is `None`, the constructor downloads two extensions from addons.mozilla.org to `<temp dir>/ff_extensions`: "I don't care about cookies" and uBlock Origin. This step needs network access.

Use the browser as a context manager. Entry starts a session and exit stops it. You can also call `new_session()` and `stop()` yourself.

## Methods

| Task | Methods |
| :--- | :--- |
| Navigation | `goto_url(url, tab_id=None)`, `scroll_down(times=1)` |
| Tabs | `open_new_tab(url, switch=True)`, `switch_to_tab(tab_id)`, `close_tab(tab_id=None)` |
| Tab state | `current_url`, `current_tab_id`, `open_tabs`, `tab2url` |
| Find elements | `search_css(...)`, `search_xpath(...)`, `get_css_selector(...)`, `get_xpath(...)`, `wait_for_css_selector(css_selector, timeout=30)`, `wait_for_xpath(xpath, timeout=30)` |
| Use an element | `click_element(...)`, `send_keys_element(keys, element)`, `submit_element(...)`, `get_element_attribute(element, attr)` |
| Find and use in one call | `find_and_click_css_selector`, `find_and_click_xpath`, `find_and_send_keys_selector`, `find_and_send_keys_xpath`, `find_and_submit_css_selector`, `find_and_submit_xpath` |
| Screenshot | `save_screenshot(path=None)`. The default path is `<temp dir>/pybrowser_screenshot.png` |
| Network requests | `iterate_requests()` gives each Selenium Wire request that it did not give before |

## Events

Register a handler with `add_event_handler(event, handler)`. The browser calls `handler(data)` with a dict. When a handler raises an exception, the browser prints the error and continues.

The `BrowserEvents` values are:

| Group | Events |
| :--- | :--- |
| Session | `BROWSER_OPEN`, `WARMING_UP`, `BROWSER_CLOSED` |
| Extensions | `EXTENSION_LOADED`, `EXTENSIONS_ALL_LOADED` |
| Pages and tabs | `WEBPAGE_OPEN`, `OPEN_URL`, `NEW_TAB`, `SWITCH_TAB`, `TAB_CLOSED` |
| Element search | `SEARCH_CSS`, `SEARCH_XPATH`, `WAIT_FOR_CSS`, `WAIT_FOR_XPATH`, `CSS_FOUND`, `XPATH_FOUND`, `CSS_NOT_FOUND`, `XPATH_NOT_FOUND` |
| Element actions | `ELEMENT_CLICKED`, `ELEMENT_SEND_KEYS`, `ELEMENT_SUBMIT` |
| Screenshot | `SCREENSHOT` |

## Example

This is a shortened copy of `examples/browser_tabs.py`. It needs Firefox, `geckodriver` and network access. It was not run for this page.

```python
from os.path import join, dirname
from time import sleep
from pombo_correio import FirefoxBrowser

geckodriver = join(dirname(__file__), "geckodriver")

with FirefoxBrowser(geckodriver, headless=False) as browser:
    assert browser.current_url == browser.homepage
    homepage_id = browser.current_tab_id

    tab_id = browser.open_new_tab("https://github.com/JarbasAl/pombo_correio")
    sleep(3)  # allow page load
    assert browser.current_tab_id == tab_id

    browser.switch_to_tab(homepage_id)
    print(browser.open_tabs)
```

The [examples folder](../examples) has more scripts.

## Exceptions

`DriverNotSet`, `NoSession`, `ElementNotFound`, `TabDiscarded`, `FireFoxCrashed`, `InvalidElement`, `InvalidTabID`, `TorNotFound`, `PreferencesFileNotFound` and `PreferencesParseError`.
