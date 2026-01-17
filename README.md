# F=ma Physics Competition Training - Registration Website

A bilingual (English/Chinese) static website for F=ma physics competition training course registration in the Boston area.

## Features

- **Bilingual Support**: Seamless switching between English and Chinese
- **Elegant Design**: Modern, professional design with smooth animations
- **Netlify Forms**: Built-in form handling without backend server
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Static HTML**: No build process required, deploy directly to Netlify

## Pages

1. **Home (index.html)**: Landing page with course information
2. **Register (register.html)**: Registration form with Netlify Forms integration
3. **Entrance Exam (exam.html)**: Information about the selection process
4. **Success (success.html)**: Confirmation page after form submission

## Deployment to Netlify

### Method 1: Drag and Drop (Easiest)

1. Go to [Netlify](https://app.netlify.com/)
2. Sign up or log in
3. Drag the entire `fma-static-site` folder to the Netlify dashboard
4. Your site is live!

### Method 2: Git Repository

1. Create a new repository on GitHub
2. Push this code to your repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin YOUR_REPO_URL
   git push -u origin main
   ```
3. Go to Netlify and click "New site from Git"
4. Connect your repository
5. Deploy settings:
   - Build command: (leave empty)
   - Publish directory: `.`
6. Click "Deploy site"

### Method 3: Netlify CLI

1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```
2. Navigate to the project folder:
   ```bash
   cd fma-static-site
   ```
3. Deploy:
   ```bash
   netlify deploy --prod
   ```

## Viewing Form Submissions

After deployment:

1. Go to your Netlify dashboard
2. Select your site
3. Click on "Forms" in the navigation
4. You'll see all form submissions with all the data
5. You can:
   - Export submissions as CSV
   - Set up email notifications for new submissions
   - Integrate with Zapier, Slack, or other services

## Setting Up Email Notifications

To receive an email when someone submits the form:

1. In Netlify dashboard, go to Site settings → Forms
2. Click "Form notifications"
3. Add "Email notification"
4. Enter your email address
5. Save

You'll now receive an email for every new registration!

## Custom Domain

To use your own domain:

1. In Netlify dashboard, go to Site settings → Domain management
2. Click "Add custom domain"
3. Follow the instructions to configure your DNS

## File Structure

```
fma-static-site/
├── index.html          # Home page
├── register.html       # Registration form
├── exam.html          # Entrance exam info
├── success.html       # Form submission success page
├── css/
│   └── style.css      # All styles
├── js/
│   └── language.js    # Language switching logic
├── netlify.toml       # Netlify configuration
└── README.md          # This file
```

## Customization

### Change Colors

Edit `css/style.css` and modify the CSS variables at the top:

```css
:root {
  --primary-blue: #2563eb;
  --primary-indigo: #4f46e5;
  --primary-purple: #7c3aed;
  /* ... more colors */
}
```

### Add More Languages

1. Add language data to `js/language.js`
2. Add corresponding `data-lang` attributes to HTML elements
3. Update the language switcher button

### Modify Form Fields

Edit `register.html` and add/remove form fields as needed. Make sure to keep:
- `name="registration"` on the form tag
- `data-netlify="true"` attribute
- `netlify-honeypot="bot-field"` for spam protection

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

Free to use for educational purposes.

## Contact

For questions about the course, please contact through the website form.
