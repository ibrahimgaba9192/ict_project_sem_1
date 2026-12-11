# Noiré Brew Website (v2)
 
A multi-page static website for **Noiré Brew**, a fictional coffee shop in Islamabad, built for the Applications of ICT website planning assignment. It uses plain HTML and CSS only, with no frameworks, build tools or JavaScript.
 
## How to run
 
1. Extract `NoireBrew_Website_v2.rar` into one folder.
2. Open `index.html` in any web browser.
 
No server or installation is needed. Keep all files in the same folder so the images and stylesheet load.
 
## Pages
 
| File | Page | What it contains |
|---|---|---|
| `index.html` | Home | Hero section, short intro blocks, three signature drinks |
| `menu.html` | Menu | Hot coffee, cold coffee and desserts with prices, plus a link to specials |
| `specials.html` | Specials | Four limited-time drinks |
| `about.html` | About | The story behind the name and three values (fresh beans, warm space, fair prices) |
| `gallery.html` | Gallery | Nine captioned photos of the interior, drinks and desserts |
| `reserve.html` | Reservations | Booking form: name, phone, date, time, number of guests (1 to 10) |
| `contact.html` | Contact | "Find us" page with a reservation button |
 
All pages share the same header, navigation bar and footer.
 
## Folder structure
 
```
NoireBrew_Website_v2/
├── index.html
├── menu.html
├── specials.html
├── about.html
├── gallery.html
├── reserve.html
├── contact.html
├── style.css            # single stylesheet for every page
├── hero.jpg
├── drink1-3.jpg         # signature drinks (latte, cappuccino, espresso)
├── menu1-6.jpg          # menu items
├── special1-4.jpg       # specials
├── interior1-5.jpg      # gallery and page images
├── map.png              # map image
└── .vscode/             # editor settings (not part of the site)
```
 
## Design
 
| Role | Colour |
|---|---|
| Black (header, footer) | `#1A1A1A` |
| Brown (navigation) | `#3B2418` |
| Cream (page background) | `#F5EDE0` |
| Gold (buttons, highlights) | `#C8963E` |
| Tan (alternate sections) | `#DDB38A` |
 
- **Fonts:** Georgia (headings) and Arial (body text).
- **Layout:** CSS Grid and Flexbox, with a responsive viewport meta tag.
- **Accessibility:** alt text on images, labelled form fields, and `aria-current="page"` on the active navigation link.
 
## Menu prices (Rs.)
 
| Item | Price |
|---|---|
| Espresso | 350 |
| Chocolate Brownie | 400 |
| Cappuccino | 500 |
| Flat White | 520 |
| Latte | 550 |
| Iced Coffee | 550 |
| Mocha | 600 |
| Cold Brew | 600 |
| Cherry Cheesecake | 650 |
| Affogato (special) | 650 |
| Iced Caramel Latte (special) | 700 |
| Pumpkin Latte (special) | 700 |
| Cookie Frappe (special) | 750 |
 
## Notes and limitations
 
- The address, email and opening hours in the footer are **sample details** (12 Sample Street, Islamabad; hello@noirebrew.example.com; daily 8:00 am to 11:00 pm).
- The reservation form is a layout only. It has no submit handling, so nothing is sent or saved.
- The Contact page currently shows only the heading and a reservation button. `map.png` is included in the folder but is not referenced by any page.
- This is a student project and not a real business.
 
## Credits
 
Group project by Zainab, Sadia and Ibrahim for Applications of ICT, Institute of Space Technology, Islamabad.
 
