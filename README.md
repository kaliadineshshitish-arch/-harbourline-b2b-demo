# Harbourline Ropes — B2B industrial website demo

A demo of the structure a B2B industrial / catalogue website needs:

- `index.html` — homepage: hero, product categories, featured products, how we work
- `product.html` — product detail: image left, technical specification table right,
  public datasheet download, restricted CAD download (login + supplier approval)
- `contact.html` — contact / quote request form
- `admin.html` — admin dashboard demo: add or delete products, approve download requests
- `styles.css` — shared styles, mobile-first

Everything is static HTML/CSS/JS. The admin data is kept in the browser
(localStorage) for the demo. A production build would move the products and
download approvals to a database and serve restricted files through a signed,
expiring link after the permission check.
