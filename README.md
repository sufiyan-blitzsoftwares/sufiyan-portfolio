# Mohammed Sufiyan — developer portfolio

A responsive, single-page portfolio built with semantic HTML, compiled Tailwind CSS, custom CSS, and vanilla JavaScript. Content and project stacks follow the supplied résumé.

## Files
- `index.html` — complete page, including all CSS and JavaScript.
- `Mohammed-Sufiyan-Resume.pdf` — résumé linked from the hero.
- `profile-avatar.svg` — original MS initials avatar and fallback for a missing replacement photo.

## Preview and deploy
Open `index.html` directly in a browser, or serve this folder with any static web server. Upload both files to the same directory on any static hosting service or cPanel `public_html`. Set `index.html` as the entry page. No npm installation, API keys, or build step is required.

The Tailwind utility stylesheet is precompiled and embedded, so no external scripts, fonts, images, or network dependencies are required to render the page. Custom CSS provides the visual design and responsive layouts. Project artwork is original typographic artwork, not screenshots of the live sites.

## Contact form
The contact form sends to the Vercel serverless function in `api/contact.js`, which delivers email through Resend to `itzsufiyan.mohammed@gmail.com`. The API key remains on the server. Direct email and phone links are also available as alternatives.

### Configure email delivery on Vercel
1. Create a Resend account and verify a domain you own. A public Vercel URL or a Gmail address cannot be used as the sender domain.
2. Create a Resend API key with permission to send email.
3. In the Vercel project, open **Settings → Environment Variables** and add `RESEND_API_KEY` (your API key) and `CONTACT_FROM_EMAIL` (an address on the verified domain, such as `Portfolio <contact@yourdomain.com>`).
4. Apply both variables to **Production** and redeploy.
5. Submit a test from the deployed site. If it fails, check the Vercel function logs and the Resend email logs.

Until both variables are configured correctly, the form will show an error instead of claiming delivery. Never put the Resend API key in `index.html`.

## Included interactions and accessibility
- Sticky navigation with active-section indicators.
- Responsive mobile menu with expanded state and Escape-to-close.
- Native form validation and live status messages.
- Skip-to-content link, semantic landmarks, labeled fields, visible focus styles, and reduced-motion support.
- Résumé download and links to the four original project domains supplied in the résumé, plus five additional project cards with placeholder URLs.
- Automatic footer year and print-specific styles.

## Editing
All content is in `index.html`. Design tokens are defined at the start of the second style block. Contact details also appear in the form script, so update both the links and script if they change. If replacing project URLs, retain `rel="noopener noreferrer"` for new-tab links.

If adding Tailwind utility classes that are not already compiled, rebuild the utility stylesheet or add the appropriate rules to the custom stylesheet. The delivered file requires no build step as-is.


## Update the new project and profile URLs
Search for `REPLACE_ME` in `index.html`. There are eight marked links:

| Item | Placeholder URL |
| --- | --- |
| LinkedIn | `https://www.linkedin.com/in/YOUR-LINKEDIN-USERNAME/` |
| GitHub | `https://github.com/YOUR-GITHUB-USERNAME` |
| Personal portfolio | `https://example.com/your-portfolio` |
| Mahabeej ERP | `https://example.com/projects/mahabeej-erp` |
| HMIS — Hospital Management | `https://example.com/projects/hmis-hospital-management` |
| Bimagine Interiors | `https://example.com/projects/bimagine-interiors` |
| Chemverto | `https://example.com/projects/chemverto` |
| Ezzy Computer | `https://example.com/projects/ezzy-computer` |

Replace each anchor's `href` with your real URL. The five new project links intentionally use the reserved `example.com` domain, not an assumed live site. Original project links are unchanged.

After replacing URLs, update placeholder wording in `aria-label` and `title`
attributes, and remove “Replace profile URL”/“Replace portfolio URL” detail
spans and the “placeholder links” wording from the profile section subtitle.
Keep the descriptive link labels and new-tab notices.

The portfolio now contains nine project cards. The Skills section also includes .NET, C#, MVC, Microservices, CodeIgniter, and ABDM integrations to reflect the additional project stacks. Existing employment details and the supplied résumé PDF have not been changed.


## Electric blue/cyan redesign
- Light mode uses cool white surfaces and electric-blue accents; dark mode uses midnight navy and cyan/blue accents.
- **Header theme control:** a squishy spring-animated switch in the header (moon → sun). It works on mobile and desktop, supports drag and keyboard, initially follows the operating system, and remembers a visitor’s choice in localStorage when available. It also works when storage is blocked.
- Blue/cyan hover treatments, animated button highlights, card elevation, and icon interactions are included. Floating hero labels and one-time scroll reveals respect the visitor’s reduced-motion preference. Touch devices do not rely on hover effects.
- Responsive layouts were checked at 320, 375, 390, 430, 740, 768, 820, 1024, 1280, 1440, and 1920 CSS pixels in both light and dark mode. No horizontal page overflow was found in these tests.

## Replace the initials avatar with your photo
1. Add a square portrait named `profile.jpg` beside `index.html` (approximately 600–900 pixels square, compressed for the web).
2. Search `REPLACE_PROFILE_PHOTO` in `index.html`.
3. On the image immediately below that comment, replace its entire `src="data:image/svg+xml,..."` attribute with `src="profile.jpg"`.
4. Change its alt text to `alt="Portrait of Mohammed Sufiyan"`.

The photo is cropped into a circle using `object-fit: cover`. Adjust `object-position` on `.profile-photo` if needed. Keep `profile-avatar.svg` in the deployment folder for the missing-photo fallback. The default initials avatar is embedded in the HTML, so it also renders in offline/sandboxed previews.


## Animated gradient, hero, loading, glass, and ambient effects
The `motion-and-glass` style block contains the latest effects:

- **Animated gradients:** the e-commerce hero headline, primary project button, and contact CTA cycle gently through blue/cyan tones.
- **Hero animations:** avatar orbit, floating skill labels, a subtle terminal cursor, and the existing entrance effects.
- **Loading feedback:** a slim top progress animation and small non-blocking loading badge appear only while the page is loading (with a 2.5-second fail-safe). A shimmer skeleton is shown only when the portrait image is actually pending. There is no artificial loading delay or page-blocking splash screen.
- **Glassmorphism:** frosted navigation, profile portrait, floating labels, and social profile cards; a pointer spotlight and hover sheen provide interaction. Browsers without backdrop-filter support get opaque, readable surfaces.
- **Ambient background:** slowly drifting blue/cyan glows and a subtle breathing grid are confined to the hero, so project descriptions remain distraction-free. Mobile uses fewer, smaller glows.

Decorative animations run continuously by default, with no pause/play button or saved pause state. Operating-system reduced-motion settings are still respected. Content stays visible with reduced motion enabled or JavaScript disabled. The spotlight is limited to fine-pointer devices; animation frames are scheduled only on pointer movement.

Test coverage includes real delayed-image loading and skeleton cleanup, continuous animation, reduced motion, theme persistence, navigation, the contact form, and no-JavaScript visibility.


## Premium UI pass

A layered `premium` style block (after `motion-and-glass`, so it wins the cascade) plus small script additions sharpen the whole page while keeping the electric blue/cyan identity:

- **Indexed sections:** every section eyebrow now carries a numbered gradient chip (01–05), and one keyword per heading uses the animated blue→cyan gradient text treatment.
- **Stats:** the About metrics are compact gradient cards whose numbers count up once when scrolled into view (numbers stay final without JavaScript and with reduced motion).
- **Experience:** company monogram chip, a live green pulse on "PRESENT", and numbered point markers instead of arrows.
- **Skills & profiles:** letter icons replaced with inline SVG icons inside gradient chips (all inline, still no external assets).
- **Projects:** cursor-following spotlight on cards, faint texture grid in each project's artwork, and the artwork title slides on hover.
- **Service filters:** pressed state gains a gradient background and a filled gradient icon chip.
- **Contact:** soft-glow top hairline and ambient orb on the panel, contact links as glass mini-cards that slide on hover, larger inputs with a focus ring.
- **Micro-interactions:** header gains a shadow after scrolling, gradient nav underline, button press feedback, staggered mobile-menu entrance, and scroll reveals now include a soft focus (blur) pull.
- **Squish switch theme toggle:** the old moon/sun button is now a vanilla port of React Bits' [SquishSwitch](https://reactbits.dev/micro/squish-switch) — a 76×38 switch with rubber-band thumb physics (settle spring with overshoot, velocity-driven stretch up to 36%, hover swell 1.035), drag-to-flip past the middle, tap slop, Escape-to-cancel, and a moon→sun crossfade inside the thumb. Colors are the component defaults (`#27272a`/`#f5f5f5` track, `#4e4e51`/`#27272a` thumb, 320 ms color fade); it keeps `role="switch"` + `aria-checked`, jumps instantly and never stretches under reduced motion, and no React or motion library was added — the springs are integrated in plain JS.

## Cursor FX

On fine-pointer devices (mouse/pen, no reduced motion) the native cursor is replaced by a layered, theme-matched effect:

- **Precision dot** — a small cyan dot locked to the pointer position, so accuracy is never lost.
- **Springy halo ring** — a translucent ring using `--accent`/`--glow` tokens trails the pointer on a damped spring (damping ratio 0.82, subtle overshoot). It swells over links, buttons, and tech chips, collapses to a beam shape over text fields, and squashes on press.
- **Ambient glow** — a large, slow-following radial glow in the theme blue adds depth without washing out text.
- **Bubble trail** — translucent blue/cyan bubbles (white highlight, glassy inset) spawn while the cursor moves, drift upward and pop; clicking bursts a small cluster. Bubbles are capped (26 alive), removed on `animationend`, and animate only `transform`/`opacity`.
- The native cursor returns over form fields, the effect fades out when the pointer leaves the window, everything is skipped on touch devices, and toggling reduced motion mid-session tears the effect down and restores the native cursor (CSS fallback included). No elements are added to the DOM until the effect initializes.

## Tech stack marquee

A running tech-stack carousel sits between the hero and the About section, replacing the small static hero stack list:

- Two counter-scrolling rows of pill chips: PHP, Laravel, WordPress, JavaScript, React.js / Shopify, HTML5, CSS, MySQL, PostgreSQL — official Simple Icons brand paths inlined as SVG (no icon fonts or external requests).
- Icons use each brand's color with a soft matching glow; chips use the theme surface tokens so both light and dark mode stay coherent (JavaScript, React, and CSS get lighter tones in dark mode for contrast).
- The track is cloned by JS into two identical halves so the `translateX(-50%)` keyframe loops seamlessly at any viewport width; chips pause on hover and lift with the standard card hover treatment.
- The static set stays readable without JavaScript; clones are `aria-hidden`. Under reduced motion there is no animation and the rows scroll horizontally instead. The strip respects both themes, masks its edges so chips fade in/out gracefully, and re-clones on resize.
- **Fixes:** the "Services" nav link now targets the real filter grid (`id="services"`), the merged experience bullet was split into two, a missing space in the diploma line was fixed, and ~110 lines of dead CSS from the old olive/green design were removed.

All additions respect reduced motion, both themes, print styles, keyboard focus, and the no-build/no-external-dependency constraints.
