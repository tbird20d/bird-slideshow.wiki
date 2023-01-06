This page is inspired by a few pages which I originally thought would be straightforward to download.
But it turns out they are not.  In particular: https://www.minecraft.net/en-us/about-minecraft
resists all attempts to download it via the python requests module, or the curl or wget commands.

It has a relocation aspect that is implemented in java.

There are other pages which have similar issues.

Once the source for a page is obtained, I think the regular method of scanning for image tags
should work (but that's hard to say).

## Chrome commands
We might be able to get the source for a page using chrome and regular chrome commands:
 * see https://developer.chrome.com/docs/extensions/reference/commands/

## Selenium
Maybe we can use selenium and the google-chrome-driver to get the page source?
  * See https://patrikmojzis.medium.com/how-to-run-selenium-using-python-on-raspberry-pi-d3fe058f011

