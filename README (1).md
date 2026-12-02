# 🌾 Farmer Buyer Marketplace

**Reduce middlemen, increase farmer income.**

A simple web application where farmers list their crops and buyers purchase them directly, at a lower price than the normal middlemen market.

**Team: QUANTUM MINDS (SKCET)**
Divyasri S, Hari Prabakaran S, Ishaanath Gokul I

## Live Demo

`https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

(Replace with your own GitHub Pages link after you publish.)

## Modules

| # | Module | What it does |
|---|--------|--------------|
| 1 | User Registration | A farmer or buyer registers with a name, role and 10-digit phone number. |
| 2 | Farmer Product Listing | Farmers pick a crop (vegetables, fruits, grains or their own), then enter quantity, farmer price and middlemen price. Products can be removed. |
| 3 | Buyer Marketplace | Buyers browse products, search by name and filter by category. Each row shows how much they save compared with the middlemen price. |
| 4 | Order & Payment | Buyers choose a product, enter a quantity and pick Cash on Delivery, UPI or Card. Stock is reduced and a thank-you message is shown. |
| 5 | Delivery Tracking | Buyers track an order by its ID. Farmers update the status: Packed, Out for Delivery or Delivered. |

## How the saving is calculated

```
You Save (%) = (Middlemen Price - Farmer Price) / Middlemen Price x 100
```

Example: Tomato, farmer price Rs.20 and middlemen price Rs.30 gives a saving of 33%.

## Technologies Used

- HTML5
- CSS3
- JavaScript (no frameworks or libraries)

## Project Structure

```
├── index.html    # the whole application (HTML + CSS + JavaScript)
└── README.md
```

## How to Run

1. Download or clone this repository.
2. Open `index.html` in any web browser.

No installation or server is needed.

## How to Publish with GitHub Pages

1. Upload `index.html` to the root of this repository.
2. Go to **Settings**, then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **main** and folder **/ (root)**, then click **Save**.
5. After 1 to 2 minutes your site is live at the link shown on that page.

## How to Use

1. **Register** as a Farmer or a Buyer.
2. As a farmer, open **Product Listing** and add crops, or click **Add all fruits and vegetables**.
3. As a buyer, open **Marketplace**, find a product and click **Order**.
4. Choose the quantity and payment method, then click **Place Order**. Note the Order ID.
5. Open **Delivery Tracking** and enter the Order ID to see the order status.

## Current Limitations

- Data (users, products and orders) is kept in the browser only while the page is open. Refreshing the page resets it.
- Payment is a demo only, and no real payment is processed.
- There is no login or password system.

## Future Improvements

- A real database and backend (for example Firebase) so data is shared between users
- Secure login for farmers and buyers
- Real payment gateway integration
- Live delivery location tracking
- Tamil and other regional language support

## License

This project was created for an academic purpose at SKCET.
