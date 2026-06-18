# Vector Clothing Store

A responsive clothing store landing page built with HTML, Bootstrap 5, and custom CSS.

---

## Design Choices

### 1. Color Scheme

A **Bootstrap primary blue** (`bg-primary`) was used for the navbar. This choice keeps the design clean and professional while leveraging Bootstrap's built-in utility, avoiding the need for custom color definitions. White text (`navbar-dark`) on the blue background ensures strong contrast and readability.

### 2. Typography

Bootstrap's default sans-serif font stack was used throughout for consistency and cross-platform reliability. The navbar brand **"Vector"** uses `fw-bold` and `fs-2` to give it visual weight and make it immediately recognizable as the store identity without needing a custom logo.

### 3. Navigation

- Brand/logo is anchored to the **left** using Bootstrap's `navbar-brand`
- Navigation links (Home, Product, About) are pushed to the **right** using `ms-auto` on the `<ul>`
- A **hamburger toggle** (`navbar-toggler`) collapses the links on smaller screens, keeping the navbar clean on mobile
- Links use **anchor scrolling** (`href="#product"`, `href="#about-us"`) for smooth single-page navigation

### 4. Product Cards

- Cards use a **fixed image height** (`height: 250px; object-fit: cover`) so all product images are uniform regardless of their original dimensions
- `h-100` ensures cards in the same row **stretch to equal height**
- `d-flex flex-column` with `mt-auto` on the "Shop now!" button keeps the **call-to-action pinned to the bottom** of every card for visual alignment
- Card width is set to `18rem` for a consistent, compact product tile feel

### 5. About Section

A **two-column layout** (`row` with two `col` divs) places the store image alongside the brand description, creating a balanced editorial feel. The text uses `fs-4` for a comfortable reading size that draws attention without competing with the product section.

### 6. Footer

A minimal centered footer contains **social media icon links** (Twitter, Instagram, Facebook) with a copyright line below. Icons are sized at `30x30px` with `mx-2` spacing to keep them evenly spaced and tappable on mobile.

---

## Responsive Design

Custom media queries in `style.css` handle layout changes across four breakpoints:

| Breakpoint                      | Behaviour                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------- |
| `≤ 576px` (phones)              | Cards stack into a single column, about section stacks vertically, brand font shrinks |
| `577px – 768px` (tablets)       | Cards display 2 per row, about section stacks vertically                              |
| `769px – 991px` (large tablets) | Cards display 2 per row with more spacing                                             |
| `≥ 992px` (desktop)             | All 4 cards in one row, about section side by side                                    |

---

## Tech Stack

- **HTML5** — semantic structure
- **Bootstrap 5.3.3** — grid, navbar, cards, utility classes
- **Custom CSS** (`style.css`) — image sizing, media queries for responsiveness

---

## Project Structure

```
store-landing-page/
├── index.html
├── style.css
└── Images and icons/
    ├── Cotton shirt.jpg
    ├── Denim jeans.jpg
    ├── Lightweight jacket.jpg
    ├── Sport sneakers.jpg
    ├── clothes.jpg
    ├── twitter.png
    ├── instagram.png
    └── facebook.png
```
