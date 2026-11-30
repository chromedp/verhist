<div align="center">
  <img src="https://raw.githubusercontent.com/chromedp/logo/main/chromedp.svg" alt="chromedp logo" height="120">
</div>

<div align="center">
  <a href="https://pkg.go.dev/github.com/chromedp/verhist" title="Documentation">Documentation</a> |
  <a href="#example" title="Example">Example</a> |
  <a href="https://github.com/chromedp/chromedp" title="chromedp">chromedp</a>
</div>

<br/>

Package `verhist` provides a simple client to retrieve the latest release
versions of Chrome using the [version history API][verhist].

[![Unit Tests][verhist-ci-status]][verhist-ci]
[![Go Reference][goref-verhist-status]][goref-verhist]
[![Discord Discussion][discord-status]][discord]

[verhist]: https://developer.chrome.com/docs/web-platform/versionhistory/guide

Can also be used to build the latest user agent for Chrome.

## Example

```go
package verhist_test

import (
	"context"
	"fmt"

	"github.com/chromedp/verhist"
)

func Example() {
	userAgent, err := verhist.UserAgent(context.Background(), "linux", "stable")
	if err != nil {
		panic(err)
	}
	fmt.Println(userAgent)
}
```

[verhist-ci]: https://github.com/chromedp/verhist/actions/workflows/test.yml (Unit Tests)
[verhist-ci-status]: https://github.com/chromedp/verhist/actions/workflows/test.yml/badge.svg (Unit Tests)
[goref-verhist]: https://pkg.go.dev/github.com/chromedp/verhist
[goref-verhist-status]: https://pkg.go.dev/badge/github.com/chromedp/verhist.svg
[discord]: https://discord.gg/WDWAgXwJqN "Discord Discussion"
[discord-status]: https://img.shields.io/discord/829150509658013727.svg?label=Discord&logo=Discord&colorB=7289da&style=flat-square "Discord Discussion"
