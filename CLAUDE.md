# CLAUDE.md - AI Assistant Guide for Epstein Repository

## Repository Overview

This is the source repository for **happilyeverepstein.com**, a personal wedding/family website. The repository contains a static HTML/CSS/JavaScript website with supporting server infrastructure directories.

**Repository URL:** `eepstein201/epstein`
**Primary Domain:** happilyeverepstein.com

---

## Directory Structure

```
/home/user/epstein/
├── public_html/           # Main website root (document root)
│   ├── index.html         # Main landing page (testing page)
│   ├── under_construction.html  # InMotion Hosting template page
│   ├── default.htm        # Default page
│   ├── 404.shtml          # Custom 404 error page
│   ├── favicon.ico        # Site favicon
│   ├── robots.txt         # Search engine crawler rules
│   ├── phpinfo.php        # PHP configuration info page
│   ├── del_index.php      # Utility script
│   ├── css/               # Stylesheets
│   │   ├── bootstrap.css  # Bootstrap framework (full)
│   │   ├── bootstrap.min.css  # Bootstrap framework (minified)
│   │   ├── bootstrap-theme.css  # Bootstrap theme
│   │   ├── bootstrap-theme.min.css  # Bootstrap theme (minified)
│   │   └── style.css      # Custom site styles
│   ├── js/                # JavaScript files
│   │   ├── bootstrap.js   # Bootstrap JavaScript (full)
│   │   ├── bootstrap.min.js  # Bootstrap JavaScript (minified)
│   │   └── npm.js         # NPM-related scripts
│   ├── jquery/            # jQuery library
│   │   └── jquery.js      # jQuery main file
│   ├── fonts/             # Web fonts
│   │   └── glyphicons-halflings-regular.*  # Bootstrap Glyphicons
│   └── photos/            # Photo gallery directory
│       └── index.html     # Photo gallery page
├── etc/                   # Server configuration files
│   └── happilyeverepstein.com/
│       └── @pwcache/      # Password cache directory
├── mail/                  # Email directories
│   └── happilyeverepstein.com/
│       ├── eric/          # Eric's mailbox
│       └── lauren/        # Lauren's mailbox
├── logs/                  # Server logs directory
├── ssl/                   # SSL certificate storage
├── tmp/                   # Temporary files and analytics
│   ├── awstats/           # AWStats web analytics
│   ├── cpbandwidth/       # cPanel bandwidth data
│   ├── webalizer/         # Webalizer web statistics
│   └── webalizerftp/      # Webalizer FTP statistics
└── README.md              # Basic repository information
```

---

## Technology Stack

### Frontend
- **HTML5** - Modern HTML markup
- **CSS3** - Custom styles + Bootstrap framework
- **Bootstrap 3.x** - Responsive CSS framework
  - Full and minified versions available
  - Bootstrap theme included
  - Glyphicons icon font
- **jQuery** - JavaScript library for DOM manipulation
- **Vanilla JavaScript** - Custom scripts

### Hosting Environment
- **Web Server:** Appears to be Apache (based on .shtml usage)
- **Hosting Provider:** InMotion Hosting (evidenced by under_construction.html template)
- **PHP Support:** Available (phpinfo.php present)
- **Analytics:** Webalizer, AWStats

---

## Key Conventions for AI Assistants

### File Modification Guidelines

1. **Primary Work Area:** `public_html/`
   - This is the web root; all publicly accessible files go here
   - Always test changes to HTML/CSS/JS files carefully

2. **Do NOT Modify:**
   - `mail/` directory - contains personal email data
   - `logs/` directory - server logs only
   - `tmp/` directory - analytics and temporary data
   - `etc/` directory - server configuration files
   - `ssl/` directory - SSL certificates

3. **CSS Best Practices:**
   - Use `public_html/css/style.css` for custom styles
   - Avoid modifying Bootstrap core files (bootstrap.css, bootstrap.min.css)
   - Maintain responsive design principles

4. **JavaScript Guidelines:**
   - Bootstrap and jQuery are already included
   - Add custom scripts to new files in `public_html/js/`
   - Maintain dependency order: jQuery → Bootstrap → Custom scripts

### HTML File Conventions

- **index.html** - Currently a simple testing page
- **under_construction.html** - InMotion Hosting template (keep for reference)
- **default.htm** - Fallback default page
- **404.shtml** - Custom error page

### Asset Organization

- **CSS:** Place all stylesheets in `public_html/css/`
- **JavaScript:** Place all scripts in `public_html/js/` or `public_html/jquery/`
- **Images/Photos:** Use `public_html/photos/` for image galleries
- **Fonts:** Web fonts go in `public_html/fonts/`
- **Icons:** Use Bootstrap Glyphicons or add custom icon fonts to `public_html/fonts/`

---

## Git Workflow

### Branch Structure

**Current Development Branch:** `claude/claude-md-mi3qzi13ipw5melz-01LGMri8UiwGxKwTPGPQVfBJ`

### Important Git Rules

1. **Always work on Claude branches:**
   - Branch names must start with `claude/`
   - Branch names must end with the session ID
   - Example: `claude/claude-md-mi3qzi13ipw5melz-01LGMri8UiwGxKwTPGPQVfBJ`

2. **Pushing Changes:**
   ```bash
   git push -u origin <branch-name>
   ```
   - CRITICAL: Branches not matching the `claude/*-<session-id>` pattern will fail with 403
   - Retry on network errors: up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

3. **Fetching/Pulling:**
   ```bash
   git fetch origin <branch-name>
   git pull origin <branch-name>
   ```
   - Prefer fetching specific branches
   - Retry on network failures with exponential backoff

4. **Commit Message Guidelines:**
   - Write clear, descriptive commit messages
   - Use present tense ("Add feature" not "Added feature")
   - Reference specific files or features changed

### Recent Commits
```
e768728 - added new index.html file to root.
ae12b56 - Added website root and other directories
9e1edd7 - Initial commit
```

---

## Development Workflows

### Adding New Pages

1. Create HTML file in `public_html/`
2. Link stylesheet: `<link href="/css/style.css" rel="stylesheet" type="text/css" />`
3. Add Bootstrap if needed:
   ```html
   <link href="/css/bootstrap.min.css" rel="stylesheet">
   <link href="/css/bootstrap-theme.min.css" rel="stylesheet">
   ```
4. Include jQuery and Bootstrap JS before closing `</body>`:
   ```html
   <script src="/jquery/jquery.js"></script>
   <script src="/js/bootstrap.min.js"></script>
   ```

### Styling Changes

1. **Custom Styles:** Edit `public_html/css/style.css`
2. **Layout/Grid:** Leverage Bootstrap grid system
3. **Components:** Use Bootstrap components (navbar, cards, buttons, etc.)
4. **Responsive Design:** Test on multiple screen sizes

### Photo Gallery Updates

1. Add images to `public_html/photos/`
2. Update `public_html/photos/index.html` with new photo references
3. Optimize images for web (compress, appropriate dimensions)
4. Consider lazy loading for performance

### Testing Changes

1. Check HTML validation
2. Test CSS across browsers
3. Verify JavaScript functionality
4. Test responsive design (mobile, tablet, desktop)
5. Check accessibility (WCAG guidelines)

---

## Common Tasks

### Update Site Content
1. Edit HTML files in `public_html/`
2. Modify text, images, or layout as needed
3. Test locally if possible
4. Commit changes with descriptive message
5. Push to designated Claude branch

### Add New Styles
1. Open `public_html/css/style.css`
2. Add new CSS rules
3. Follow existing naming conventions
4. Test visual changes
5. Commit and push

### Add New JavaScript Functionality
1. Create new `.js` file in `public_html/js/`
2. Include script tag in HTML files that need it
3. Ensure jQuery/Bootstrap dependencies are loaded first
4. Test functionality
5. Commit and push

### Update Photos
1. Add/replace image files in `public_html/photos/`
2. Update gallery HTML in `public_html/photos/index.html`
3. Ensure proper alt text for accessibility
4. Optimize file sizes
5. Commit and push

---

## File Permissions and Security

- **Do NOT commit** sensitive files:
  - Email contents from `mail/`
  - SSL private keys from `ssl/`
  - Server logs from `logs/`
  - Password caches from `etc/`

- **Safe to commit:**
  - All files in `public_html/` (these are publicly accessible anyway)
  - README.md and documentation
  - This CLAUDE.md file

---

## Dependencies

### CSS Framework
- Bootstrap 3.x (full and minified versions included)
- Bootstrap Theme (full and minified versions included)

### JavaScript Libraries
- jQuery (included in `public_html/jquery/`)
- Bootstrap JavaScript (included in `public_html/js/`)

### Fonts
- Glyphicons Halflings (Bootstrap icon font)

### External Resources
- Google Fonts (referenced in under_construction.html)

---

## Known Files and Their Purposes

| File | Purpose |
|------|---------|
| `public_html/index.html` | Main landing page (currently shows "Testing") |
| `public_html/under_construction.html` | InMotion Hosting template - keep for reference |
| `public_html/default.htm` | Default fallback page |
| `public_html/404.shtml` | Custom 404 error page |
| `public_html/phpinfo.php` | PHP configuration information |
| `public_html/robots.txt` | Search engine crawler directives |
| `public_html/css/style.css` | Custom site styles |
| `public_html/css/bootstrap*.css` | Bootstrap framework and theme |
| `public_html/js/bootstrap*.js` | Bootstrap JavaScript |
| `public_html/jquery/jquery.js` | jQuery library |

---

## Troubleshooting

### Push Fails with 403
- Verify branch name starts with `claude/` and ends with session ID
- Check remote URL is correct: `http://local_proxy@127.0.0.1:62473/git/eepstein201/epstein`

### Changes Not Appearing
- Verify files are in `public_html/` directory
- Check file permissions
- Clear browser cache
- Verify web server is serving from correct document root

### CSS Not Loading
- Check file paths are absolute from root: `/css/style.css` not `css/style.css`
- Verify CSS file exists and is readable
- Check browser developer console for 404 errors

### JavaScript Errors
- Ensure jQuery loads before Bootstrap
- Check browser console for specific error messages
- Verify script paths are correct

---

## Quick Reference Commands

```bash
# Check current status
git status

# View recent commits
git log --oneline -10

# Create and switch to new branch
git checkout -b claude/descriptive-name-<session-id>

# Stage all changes
git add .

# Commit with message
git commit -m "Descriptive commit message"

# Push to remote
git push -u origin <branch-name>

# View file structure
ls -la public_html/

# Find specific files
find public_html/ -name "*.html"
```

---

## Notes for AI Assistants

1. **This is a personal website** - Be respectful of personal content and privacy
2. **Simple stack** - HTML/CSS/JS only, no build process or npm dependencies
3. **Bootstrap 3** - Use Bootstrap 3 documentation, not Bootstrap 4/5
4. **Static hosting** - No backend frameworks, database, or server-side rendering
5. **Legacy structure** - May contain legacy cPanel/InMotion Hosting files
6. **Email configured** - The domain has email setup for eric@ and lauren@
7. **Analytics** - Webalizer and AWStats are configured for site statistics

---

## Resources

- [Bootstrap 3 Documentation](https://getbootstrap.com/docs/3.4/)
- [jQuery Documentation](https://api.jquery.com/)
- [HTML5 Specification](https://html.spec.whatwg.org/)
- [CSS3 Reference](https://developer.mozilla.org/en-US/docs/Web/CSS)

---

**Last Updated:** 2025-11-17
**Repository Owner:** eepstein201
**Primary Contact:** Maintained via git repository
