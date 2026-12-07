# Md. Tanvir Hossain — Personal Portfolio

Personal portfolio and online CV website.

**SAVE MY CONTACT**  
### One scan. All my professional links.

Scan the QR code on my portfolio to save my contact details and open my professional links. No need to type everything manually. 🙂

**Live website:** https://thnayem.github.io/

## Contact QR Code

**SAVE MY CONTACT**

### One scan. All my professional links.

Scan the QR code on the homepage to save my contact details and access my professional links. No need to type everything manually. 🙂

The QR code contains a vCard with:
- Name: Md. Tanvir Hossain
- Mobile: +8801677963499
- Email: thnayem@gmail.com
- Portfolio: https://thnayem.github.io
- LinkedIn: https://www.linkedin.com/in/thnayem/
- GitHub: https://github.com/thnayem
- WhatsApp: https://wa.me/mthnayem

### Website implementation

- The QR code is displayed in the homepage contact area, before the CV section.
- The QR code is generated from vCard contact data and includes the portfolio, LinkedIn, GitHub and WhatsApp URLs.
- The profile photo is displayed as a small centered overlay on the QR code.
- The section is styled in `assets/site.css` and adapts to desktop and mobile layouts.
- The QR image is loaded from an external QR code image service; an internet connection is required to load it.

### Updating the QR code

If contact details or profile links change, update the vCard data in the QR image URL in `index.html`. Keep the encoded vCard fields in sync with the contact details shown on the website. Test the QR code with a phone after making changes, before printing or sharing it.

## Deployment

This is a GitHub Pages user site. The site is published from the `main` branch, root folder (`/`).

## Structure

- `index.html` — homepage, portfolio content and contact QR section
- `assets/site.css` — responsive styles
- `assets/site.js` — navigation and current-year behavior

The site presents professional experience in generalized terms and avoids disclosing private employer infrastructure details.
