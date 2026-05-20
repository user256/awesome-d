# Navigation Components for Design Guides

This directory contains reusable navigation components that can be easily integrated into any design guide or documentation system.

## Components Available

### 1. Full Sidebar Navigation (`sidebar-nav.html`)
A collapsible sidebar navigation with multi-level menu support.

**Features:**
- Collapsible sidebar with hamburger menu toggle
- Mega navigation dropdowns with grid layouts
- Submenu support for nested navigation
- Mobile-responsive with smooth transitions
- Active state highlighting
- Click-outside-to-close functionality

**Usage:**
```html
<!-- Include the CSS and HTML from sidebar-nav.html -->
<link rel="stylesheet" href="nav/sidebar-nav.html">
```

### 2. Mega Navigation (`meganav.html`)
A top navigation bar with hover-activated dropdown menus.

**Features:**
- Horizontal navigation with mega dropdowns
- Grid-based dropdown content
- Hover-activated dropdowns with smooth animations
- Mobile-responsive (static on mobile)
- Professional styling with shadows and transitions

**Usage:**
```html
<!-- Include the CSS and HTML from meganav.html -->
<link rel="stylesheet" href="nav/meganav.html">
```

## Integration Guide

### Quick Setup
1. **Copy the HTML structure** from the desired component file
2. **Link the CSS file** in your HTML head
3. **Include the JavaScript** at the bottom of your page
4. **Customize colors** to match your brand

### Customization
All components use CSS variables that can be easily overridden:

```css
:root {
  --primary-color: #007bff;    /* Change to your brand color */
  --background-color: #ffffff; /* Change to your background */
  --text-color: #333;          /* Change to your text color */
  --border-color: #e9ecef;     /* Change to your border color */
}
```

### Mobile Considerations
- Sidebar automatically collapses on screens < 768px
- Mega dropdowns become static on mobile for better touch interaction
- Hamburger menu appears on mobile devices
- All transitions are optimized for performance

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Graceful degradation in older browsers
- Touch-friendly on mobile devices

## Code Snippets

### Basic Navigation Structure
```html
<nav class="nav-container">
  <div class="nav-header">
    <h2 class="nav-title">Your Title</h2>
  </div>
  <div class="nav-menu">
    <a href="#home" class="nav-item active">Home</a>
    <a href="#about" class="nav-item">About</a>
  </div>
</nav>
```

### Mega Navigation Structure
```html
<li class="nav-item" onmouseenter="showDropdown('products')" onmouseleave="hideDropdown('products')">
  Products ▼
  <div class="mega-dropdown" id="products-dropdown">
    <div class="mega-content">
      <a href="#product1" class="mega-item">Product 1</a>
      <a href="#product2" class="mega-item">Product 2</a>
    </div>
  </div>
</li>
```

### JavaScript Functions
```javascript
// Toggle sidebar navigation
function toggleNav() {
  const sidebar = document.getElementById('sidebar');
  sidebar.classList.toggle('collapsed');
}

// Show/hide mega dropdowns
function showDropdown(menuId) {
  const dropdown = document.getElementById(menuId + '-dropdown');
  dropdown.classList.add('show');
}
```

## Styling Hooks

The components use CSS classes that can be easily targeted for custom styling:

- `.nav-container` - Main navigation wrapper
- `.nav-item` - Individual navigation items
- `.nav-item.active` - Currently active navigation item
- `.mega-dropdown` - Dropdown content container
- `.mega-item` - Individual mega menu items
- `.nav-toggle` - Mobile hamburger button

## Performance Notes

- Uses CSS transitions instead of JavaScript animations where possible
- Minimal JavaScript for maximum performance
- Efficient event delegation for dropdown handling
- Optimized for both desktop and mobile experiences
