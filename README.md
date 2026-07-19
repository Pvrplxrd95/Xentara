# 🌿 Xentara Life - Wellness & Lifestyle Platform

A modern wellness lifestyle website and community platform built with **Shopify Liquid** templates. Xentara Life focuses on holistic health, sustainable living, and personal wellbeing through curated content, products, and community engagement.

🌐 **Website**: [xentara.co.za](https://xentara.co.za) *(Coming Soon)*

---

## 🎯 Vision

**Xentara Life** is dedicated to promoting a holistic approach to wellness that integrates:
- 🧘 **Physical Health** - Fitness, nutrition, and movement
- 🧠 **Mental Wellbeing** - Mindfulness, meditation, and mental health
- 🌱 **Sustainability** - Eco-conscious living and environmental awareness
- 💫 **Spiritual Growth** - Personal development and inner peace
- 🤝 **Community** - Supporting each other on wellness journeys

---

## 📋 Core Features

### 🛍️ Product Categories

- **Wellness Products**
  - Supplements & Superfoods
  - Fitness & Sports Equipment
  - Meditation & Yoga Gear
  - Recovery & Self-Care

- **Educational Content**
  - Blog Articles
  - Video Tutorials
  - Downloadable Guides
  - Expert Interviews

- **Community Hub**
  - Member Discussions
  - Challenge Programs
  - Success Stories
  - Local Events

---

## 🏗️ Technical Stack

| Component | Technology |
|-----------|-----------|
| **Platform** | Shopify |
| **Theme Language** | Liquid (Shopify Template Language) |
| **Styling** | CSS3 with Responsive Design |
| **Frontend** | HTML5, JavaScript, AJAX |
| **E-Commerce** | Shopify Native |
| **CMS** | Shopify CMS |
| **Payment** | Shopify Payments + Multiple Gateways |

---

## 📁 Project Structure

```
Xentara/
├── config/
│   └── settings_data.json       # Theme configuration
├── snippets/
│   ├── header.liquid            # Header component
│   ├── footer.liquid            # Footer component
│   ├── product-card.liquid      # Product display
│   └── [other components]
├── sections/
│   ├── hero.liquid              # Hero banner
│   ├── featured-products.liquid # Featured section
│   ├── testimonials.liquid      # Customer reviews
│   └── [page sections]
├── templates/
│   ├── index.liquid             # Homepage
│   ├── product.liquid           # Product page
│   ├── collection.liquid        # Collection page
│   ├── page.liquid              # General pages
│   ├── blog.liquid              # Blog listing
│   ├── article.liquid           # Blog post
│   └── [other templates]
├── assets/
│   ├── style.css                # Main stylesheet
│   ├── script.js                # JavaScript utilities
│   └── images/                  # Image assets
├── theme.json                   # Theme configuration
└── README.md                    # This file
```

---

## 🚀 Features

### 🛒 E-Commerce
✅ **Product Catalog** - Browse wellness products by category  
✅ **Smart Search** - Find products instantly  
✅ **Product Reviews** - Customer ratings and testimonials  
✅ **Wishlist** - Save items for later  
✅ **Secure Checkout** - Multiple payment options  

### 📚 Content Hub
✅ **Blog** - Wellness tips, recipes, and guides  
✅ **Video Gallery** - Tutorials and interviews  
✅ **Guides** - Free downloadable wellness resources  
✅ **Newsletter** - Weekly wellness tips and updates  

### 👥 Community
✅ **Member Forum** - Connect with like-minded individuals  
✅ **Challenges** - 30-day wellness challenges  
✅ **Events** - Local workshops and meetups  
✅ **Success Stories** - Member transformations  

### 📊 Wellness Tracking
✅ **Progress Tracking** - Monitor your wellness journey  
✅ **Personalized Recommendations** - Tailored suggestions  
✅ **Dashboard** - Your wellness hub  
✅ **Reports** - Insights and achievements  

---

## 🎨 Design Features

### Responsive Design
- **Mobile-First** Approach
- **Tablet Optimized** Layouts
- **Desktop-Friendly** Interface
- **Fast Load Times** - Optimized for performance
- **Accessibility** - WCAG compliant

### User Experience
- **Intuitive Navigation** - Easy to find what you need
- **Beautiful Imagery** - High-quality wellness photography
- **Smooth Animations** - Engaging interactions
- **Dark/Light Mode** - User preference support
- **Personalization** - Tailored content and recommendations

---

## 🛠️ Shopify Setup Guide

### Prerequisites
- Shopify account (any plan)
- Basic understanding of Shopify
- Git (for version control)
- Shopify CLI (optional)

### Installation

#### Method 1: Using Shopify Admin
1. Go to **Shopify Admin > Online Store > Themes**
2. Click **Add theme**
3. Upload this theme or connect repository
4. Customize in Theme Editor
5. Publish when ready

#### Method 2: Using Shopify CLI (Recommended)
```bash
# Install Shopify CLI
brew install shopify-cli  # macOS

# Clone repository
git clone https://github.com/Pvrplxrd95/Xentara.git
cd Xentara

# Link to your store
shopify theme dev

# This opens a dev preview on your store
# Edit files and see changes in real-time

# Push to store
shopify theme push
```

#### Method 3: From GitHub
1. In Shopify Admin, go to **Themes**
2. Click **Add theme** → **Upload**
3. Select ZIP of this repository
4. Customize and publish

---

## ⚙️ Configuration

### Basic Settings

Edit `config/settings_data.json`:

```json
{
  "current": {
    "colors_solid_button_labels": "rgba(0,0,0,0.9)",
    "colors_accent_1": "#006241",
    "colors_accent_2": "#ffe4e1",
    "logo_max_width": 100,
    "footer_social_enable": true
  }
}
```

### Theme Customization

In Shopify Admin > **Customize Theme**:

1. **Logo & Branding**
   - Upload your logo
   - Set brand colors
   - Customize typography

2. **Navigation**
   - Add menu items
   - Configure dropdown menus
   - Set up footer menu

3. **Homepage**
   - Add/edit banner sections
   - Configure featured products
   - Customize testimonials

4. **Product Pages**
   - Set product layout
   - Configure related products
   - Customize reviews section

---

## 📝 Content Management

### Adding Products
1. **Shopify Admin > Products > Add product**
2. Fill in details:
   - Title & Description
   - Price & Variants
   - Images & Videos
   - Collections & Tags
3. Publish

### Creating Blog Posts
1. **Shopify Admin > Content > Blog posts > Add post**
2. Write content with rich text editor
3. Add featured image
4. Publish and share

### Managing Collections
1. **Shopify Admin > Products > Collections**
2. Create collection
3. Add products manually or by condition
4. Customize collection page

---

## 💳 Payment Setup

Supported Payment Gateways:
- ✅ Shopify Payments (Recommended)
- ✅ PayPal
- ✅ Stripe
- ✅ Square
- ✅ African Payment Providers (Paystack, Flutterwave)

**Configuration**: Shopify Admin > **Settings > Payment methods**

---

## 🌐 Domain & Hosting

### Domain
1. Use Shopify Domains (recommended)
2. Or connect custom domain
3. Set up SSL certificate (automatic)

### CDN & Performance
- Shopify CDN included
- Image optimization built-in
- Fast global delivery
- 99.9% uptime SLA

---

## 📱 Mobile Optimization

✅ **Responsive Breakpoints**:
- Mobile: 0-749px
- Tablet: 750-1023px
- Desktop: 1024px+

✅ **Mobile Features**:
- Touch-friendly buttons
- Optimized images
- Faster load times
- Mobile payment methods

---

## 🔐 Security & Privacy

- ✅ **SSL/TLS Encryption** - All data encrypted
- ✅ **PCI Compliance** - Secure payment processing
- ✅ **Privacy Policy** - GDPR/POPIA compliant
- ✅ **Data Protection** - Customer data secure
- ✅ **Regular Backups** - Shopify automated backups

---

## 🚀 Deployment

### Deploy to Shopify
```bash
# Using Shopify CLI
shopify theme push

# Or through Shopify Admin interface
```

### Publish Theme
1. In Shopify Admin > **Themes**
2. Find your theme
3. Click **...** > **Publish**

---

## 📊 Analytics & Performance

### Track Metrics
- **Sales** - Revenue and transaction data
- **Traffic** - Visitor analytics
- **Conversion Rate** - Purchase tracking
- **Popular Products** - Best sellers
- **Customer Behavior** - User journey

**Access**: Shopify Admin > **Analytics > Reports**

---

## 🎯 SEO Optimization

✅ **Built-in SEO**:
- Meta descriptions for products/pages
- XML sitemaps auto-generated
- Mobile-friendly design
- Fast page load times
- Structured data markup

✅ **Best Practices**:
- Keyword-rich titles
- Descriptive alt text for images
- Internal linking strategy
- Regular blog updates

---

## 🐛 Troubleshooting

### Theme Not Showing Changes
```bash
# Clear cache
shopify theme pull --unpublished
shopify theme dev
```

### Images Not Loading
- Check image URLs in settings
- Verify file permissions
- Re-upload images via Shopify Admin

### Performance Issues
- Enable image optimization
- Reduce app installations
- Limit custom CSS/JS
- Use Shopify CDN

---

## 📚 Resources

### Shopify Documentation
- [Shopify Liquid Documentation](https://shopify.dev/api/liquid)
- [Theme Development](https://shopify.dev/themes)
- [API Reference](https://shopify.dev/api)

### Learning Resources
- [Shopify Help Center](https://help.shopify.com)
- [Shopify Community Forums](https://community.shopify.com)
- [YouTube - Shopify Resources](https://www.youtube.com/user/shopify)

---

## 🤝 Contributing

Found an issue or have suggestions?

1. **Report Bug**: GitHub Issues
2. **Suggest Feature**: GitHub Discussions
3. **Submit PR**: Fork → Branch → Commit → Push → PR

### Development Guidelines
- Follow Shopify Liquid conventions
- Test on mobile and desktop
- Document customizations
- Keep code clean and organized

---

## 📄 License

© 2025 Xentara Life. All rights reserved.

This theme is proprietary and designed specifically for wellness and lifestyle brands.

---

## 🔗 Links & Resources

### Related Projects
- [Purple Ray Group](https://purpleraygroup.vercel.app) - Main portfolio
- [Trade Pulse Technologies](https://tradepulsetech.rf.gd) - FinTech platform
- [Predesigns Clothing](https://predesigns.rf.gd) - Fashion brand

### Social Media
- **Instagram**: [@xentara_life](https://instagram.com/xentara_life)
- **Twitter/X**: [@XentaraLife](https://x.com/xentara_life)
- **LinkedIn**: [Xentara Life](https://linkedin.com/company/xentara)

---

## 📞 Support & Contact

### Get Help
- 📧 **Email**: support@xentara.co.za
- 💬 **Live Chat**: Available on website
- 🤝 **Community**: Join our Discord

### Partnerships
- **Brands**: partnerships@xentara.co.za
- **Affiliates**: affiliates@xentara.co.za
- **Media**: press@xentara.co.za

---

## 🙏 Acknowledgments

- **Shopify** for the excellent e-commerce platform
- **Our Community** for feedback and support
- **Wellness Experts** who inspire our content
- **Local Brands** partnering with us

---

**Built with ❤️ using Shopify Liquid**

*Xentara Life - Where Wellness Meets Community*

**Last Updated**: July 2026
