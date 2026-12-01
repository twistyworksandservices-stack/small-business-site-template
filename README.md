# Small business site template

A clean, static website for a fictional clinic called Rivergum Remedial Massage. It is a starting point you can reskin for a real small business.

There is no build step. Open the files in a browser, or serve the folder with any static host.

## What's included

- Home, Services, About and Contact pages
- A simple mobile menu
- A contact form that does not send anywhere until you hook it up
- Example prices, hours and contact details, clearly marked as demo data

## How to use

1. Clone or download this repo.
2. Replace the business name, services, hours, prices and contact details with your own.
3. Change the colours in `css/styles.css`. The variables are at the top of the file.
4. Open `index.html` in a browser to preview, or serve the folder:

```bash
npx serve .
```

5. When you are ready, host the folder on any static host (Netlify, Cloudflare Pages, GitHub Pages or similar).

The contact form is a demo. It shows a thank-you message and does not send email. To make it work, point the form at your own form backend or an n8n webhook. There is a matching enquiry workflow in the [n8n-workflow-pack](https://github.com/twistyworksandservices-stack/n8n-workflow-pack) repo.

## Demo contact details

These are fake on purpose. Change them before you use the site for real.

- Email: hello@example.com
- Phone: (02) 5550 1234
- Address: 12 Example Street, Rivergum NSW 2999

## Licence

MIT. See [LICENSE](LICENSE).
