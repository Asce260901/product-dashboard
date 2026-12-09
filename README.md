# Product Dashboard

A vanilla JavaScript product dashboard that loads furniture data from a live API and shows it as a card grid. Products appear four at a time with a **Load More** button, and a **Reset** button returns to the first page.

## Skills Used

- **JavaScript (ES6+)** - destructuring, template literals, array `slice`
- **REST API calls** - `fetch()` with both `.then()` chains and `async/await`
- **Error handling** - `try/catch` and `.catch()` for failed requests
- **DOM manipulation** - builds product cards in code and updates the page without a reload
- **HTML and CSS** - responsive card grid

## How It Works

On load, the script fetches the product list from `https://www.course-api.com/javascript-store-products`. It keeps the full list in memory and tracks how many products are shown. Each click on **Load More** slices the next four products, builds a card for each (image, name, and price converted from cents to dollars), and hides the button once everything is shown. **Reset** clears the grid and starts over from the first four.

## How to Run

```bash
git clone https://github.com/Asce260901/product-dashboard.git
cd product-dashboard
python3 -m http.server 8000
```

Open http://localhost:8000. An internet connection is needed because the data comes from the live API.

## Author

Alejandro Martinez  
Business Analytics & Information Systems | University of South Florida  
GitHub: [Asce260901](https://github.com/Asce260901)
