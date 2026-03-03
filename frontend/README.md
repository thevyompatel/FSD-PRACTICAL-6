# TechStore Frontend

Modern dark-themed e-commerce frontend for electronics shopping.

## 📁 Files

- `index.html` - Homepage with product listings
- `login.html` - User authentication page
- `styles.css` - Dark theme styling with responsive design
- `script.js` - Shopping cart logic, API calls, and interactions

## 🎨 Features

### Homepage (index.html)
- Hero section with call-to-action
- Product grid with 8 electronics items
- Quantity controls with +/- buttons
- Real-time price calculations
- Add to cart functionality
- Cart modal with item management
- Checkout modal with order form

### Login Page (login.html)
- Email/password form
- Input validation
- Remember me option
- Social login buttons
- Responsive layout

### Styling (styles.css)
- Dark blue theme (#0f172a, #1e293b)
- CSS Grid for product layout
- Flexbox for components
- Smooth animations
- Mobile-responsive design
- Cart and checkout modals

### JavaScript (script.js)
- Cart management (add, update, remove)
- Quantity adjustments in cart
- LocalStorage persistence
- Form validation
- API integration ready
- Modal controls
- Notification system

## 🚀 Usage

### Standalone
Open `index.html` directly in a browser for frontend-only demo.

### With Backend
The backend serves these files automatically at `http://localhost:3000`

## 🔧 Configuration

### API Integration
Currently uses LocalStorage. To connect to backend API, update fetch calls in `script.js`:

```javascript
// Example: Fetch products from API
fetch('/api/products')
  .then(response => response.json())
  .then(data => displayProducts(data));
```

### Currency
All prices are in Rupees (₹). Change currency symbol in HTML and JavaScript as needed.

## 📱 Responsive Breakpoints

- **Mobile**: < 480px
- **Tablet**: 480px - 768px
- **Desktop**: > 768px

## 🎯 Key Functions

### Cart Operations
- `addToCart(quantity, productName, total, imageSrc)` - Add product to cart
- `increaseCartQuantity(index)` - Increase item quantity
- `decreaseCartQuantity(index)` - Decrease item quantity
- `removeFromCart(index)` - Remove item from cart
- `clearCart()` - Empty cart
- `displayCartItems()` - Render cart contents

### UI Controls
- `openCart()` - Show cart modal
- `closeCart()` - Hide cart modal
- `openCheckout()` - Show checkout form
- `closeCheckout()` - Hide checkout form

### Form Handling
- Login form validation
- Checkout form validation
- Email format checking
- Required field validation

## 🌙 Dark Theme Colors

```css
--primary-color: #3b82f6     /* Blue */
--bg-dark: #0f172a           /* Dark navy */
--bg-secondary: #1e293b      /* Slate */
--text-dark: #e5e7eb         /* Light gray text */
--border-color: #334155      /* Dark borders */
```

## 🛠️ Customization

### Adding Products
Edit the product card HTML in `index.html`:

```html
<div class="product-card">
    <img src="image-url" alt="Product">
    <div class="product-info">
        <h3 class="product-name">Product Name</h3>
        <p class="product-description">Description</p>
        <span class="product-price" data-price="999.99">₹999.99</span>
        <!-- quantity controls -->
        <button class="add-to-cart">Add to Cart</button>
    </div>
</div>
```

### Modifying Styles
All styles are in `styles.css`. Key sections:
- Navigation (`.navbar`)
- Product Grid (`.product-grid`)
- Cart Modal (`.cart-modal`)
- Checkout (`.checkout-modal`)
- Forms (`.form-group`)

## 📦 Dependencies

No external dependencies! Pure HTML, CSS, and JavaScript.

## 🎓 Learning Points

This frontend demonstrates:
- Modern CSS (Grid, Flexbox)
- JavaScript ES6+ features
- LocalStorage API
- Form validation
- Modal windows
- Responsive design
- Event handling
- DOM manipulation

---

**Part of TechStore E-commerce Platform**
