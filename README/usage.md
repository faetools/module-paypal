Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-paypal
```

Then name the client ID of your PayPal app, which is public, unlike its secret:

```yaml
params:
  paypal:
    clientID: YOUR_CLIENT_ID
```

Without one, the button runs in PayPal's sandbox, where no money moves, and the build warns of it.

The shortcode takes the ID of a subscription plan, which starts with `P-`, and the style of the button, in [PayPal's words](https://developer.paypal.com/sdk/js/reference/#style):

```go-html-template
{{< paypal/button-subscription id=P-YOUR_PLAN_ID shape=pill color=white layout=vertical label=subscribe >}}
```

The build asks PayPal whether it knows the client ID, and fails if not, so it needs the network.
