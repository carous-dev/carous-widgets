# Carous Connect Widget

One contact button for a dealer website: live chat, WhatsApp, call back, test drives and part exchange. It took the place of the WhatsApp Enquiry widget at the same address, so websites that already load that script need no change.

## Add It To A Website

```html
<script src="https://widgets.carous.co.uk/widgets/whatsapp-enquiry/latest/whatsapp-enquiry.js" data-dealer-client-id="DEALER-ID" defer></script>
```

That is the whole setup. A script tag with `data-lead-owner="DEALER-ID"` works too.

## Where Everything Comes From

What the dealer chose in the DMS (Website > Contact widget) always wins. For the rest:

| | First | Then |
| --- | --- | --- |
| Main colour | `data-accent-color` | `--color-primary`, `--primary`, `--accent-primary`, `--primary-red`, `--accent`, then the page's `theme-color` |
| Background and text | `data-surface-color`, `data-text-color` | `--color-surface`, `--color-text` |
| Font | The font of the page's `body` | |
| Corners | `--wa-radius-scale` (1 = rounded, 0 = square) | |
| Dealer name, phone, WhatsApp | `data-dealer-name`, `data-phone-number`, `data-whatsapp-number` | The dealer's profile |
| Opening hours | The dealer's saved hours | `openingHoursSpecification` or `openingHours` in the page's structured data |
| Privacy page | The first link on the page with "privacy" in its address | |

Text on the main colour is always white, so a colour such as orange is made deeper until that reads well. A very light one (yellow, amber) never sits behind text: bars and buttons are dark, and the colour is used for icons and lines. Other text is darkened or lightened when it couldn't be read.

## The Older WhatsApp Widget

`classic.js` in this folder is the WhatsApp Enquiry widget as it was. The script loads it, with the same `data-*` attributes, when:

- there is no numeric dealer id on the script tag (the marketplace, Brand Studio previews)
- `data-business-type="autoparts"` is set
- the dealer isn't switched over yet, or our API can't be reached

Carous switches a dealer over in the DMS: Dealers > the dealer > Features > Contact widget. `CONNECT_ROLLOUT` in the API's `.env` is only for everybody at once: `all`, or `off` to put everybody back on the older widget within minutes. The attributes of the older widget are in `packages/whatsapp-enquiry/README.md`.

## The Car On The Page

Found by itself on Carous websites, and on any page with schema.org `Car` or `Vehicle` data. A page can also say it, the same way as before:

```html
<script>
  window.CarousWhatsAppEnquiry = {
    ...window.CarousWhatsAppEnquiry,
    subject: { vehicle: { label: "2022 Volkswagen Golf", make: "Volkswagen", model: "Golf", registration: "AB22 CDE", price: 15995, mileage: 42000, image: "/golf.jpg" } }
  };
  window.CarousWhatsAppEnquiry.setSubject?.(window.CarousWhatsAppEnquiry.subject);
</script>
```

`setSubject(null)` when leaving the page. `window.CarousConnect.setVehicle(car)` does the same for just the car.

## Opening It From A Button

```html
<button type="button" onclick="CarousConnect.open('drive')">Book a test drive</button>
```

Screens: `home`, `chat`, `whatsapp`, `call`, `drive`, `px`. `CarousConnect.close()` minimises it. While the older widget is showing, these do nothing.

## Statistics

When the page has a `dataLayer` (Google Tag Manager), it adds `{ event: "carous_connect", connect_action, connect_detail }` for: `open`, `lead` (with `chat`, `whatsapp`, `callback`, `drive`, `px` or `photos`), `whatsapp` and `call`. Nothing the buyer typed is ever included.

## Content Security Policy

If the website has one, allow `widgets.carous.co.uk` in `script-src` and `img-src`, `api.carous.co.uk` in `connect-src`, and `cdn.carous.co.uk` (photos in the chat) and `blob:` in `img-src`.
