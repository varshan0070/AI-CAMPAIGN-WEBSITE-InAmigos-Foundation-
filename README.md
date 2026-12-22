# BachpanShala — InAmigos Foundation Campaign Website

A responsive, editorial-style campaign landing page for Project BachpanShala. Built with semantic HTML, CSS and vanilla JavaScript for easy editing and deployment. Vite is included as an optional static build tool.

## Preview locally

Install dependencies and run the local preview:

```bash
npm install
npm run dev
```

You can also open `index.html` directly in a browser.

## Deploy

### Vercel
1. Push this folder to a GitHub repository.
2. Import the repository into Vercel.
3. Choose **Other** as the framework preset.
4. Build command: `npm run build`.
5. Output directory: `dist`.

### Lovable
Use Lovable to create a new project and paste/import the page source for AI-powered refinement. This is a ready-to-run static source package; it has not been published through your Lovable account.

## Campaign facts

Content is based on InAmigos Foundation's public BachpanShala page and campaign story:
- https://inamigosfoundation.org.in/causes/bachpanshala
- https://inamigosfoundation.org.in/blog/bachpanshala-shaping-dreams

The impact section uses the official page's published "1,000s" children reached through learning sessions statement. No other numerical impact figures have been invented.

## Volunteer form

The form validates required fields and opens a prefilled email to `support@inamigosfoundation.org.in`. It does not store or transmit form data to a database. A production form should be connected to a secure backend with the foundation's approval.

## AI tools used

- ChatGPT: campaign structure, copywriting, visual direction and code implementation assistance.
- Lovable: intended AI-assisted refinement/publishing platform; final Lovable account publishing still needs to be completed.

## Photography

Images are remotely loaded from Unsplash and are illustrative education photography, not verified photographs of BachpanShala beneficiaries. Replace with approved official campaign photographs before final public promotion if available.


## Run locally

This is a lightweight Vite static site. From this folder run:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. Do not open `index.html` through a file preview pane; the page needs to be served so its stylesheet and assets load correctly.


## Advanced interactive features

- Animated, keyboard-accessible learning journey with four selectable stages.
- Interactive supporter matcher that suggests volunteering, official campaign support, or campaign sharing.
- Native device sharing when supported, plus copy-link fallback.
- Share dialog with accessible modal behavior and Escape-to-close.
- Scroll-aware active navigation indicators.
- Pointer-responsive light effects on interactive panels (desktop only).
- Existing scroll reveals, animated ticker, gallery lightbox, hover tilt, reading progress and back-to-top control.
- Respects the user's reduced-motion accessibility preference.

The interactive supporter matcher does not collect personal information or make unsupported impact claims. The volunteer form remains an email handoff and is not a database-backed registration system.
