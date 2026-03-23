# Skill: Website Quality Control Audit

## Name
website_quality_control_audit

## Description
Performs an automated quality control (QC) audit on a website prior to client delivery.  
Checks cover accessibility, performance, SEO, responsiveness, functionality, and security compliance.  
Generates actionable reports and recommendations aligned with client specifications.

---

## Inputs
- **site_url** *(string, required)* – The staging or production URL to test.  
- **project_spec** *(string/JSON, required)* – Client requirements and feature expectations.  
- **checklist_override** *(JSON, optional)* – Overrides or skips specific QC checks.  
- **auth_tokens** *(object, optional)* – Login credentials or headers for restricted staging sites.

---

## Checks
### Accessibility
- Run automated audit via [axe-core] or Lighthouse accessibility mode.  
- Check for alt text, semantic HTML, ARIA roles, and color contrast compliance.

### Performance
- Use Lighthouse or PageSpeed Insights API to evaluate load metrics (LCP, CLS, TBT, FCP).  
- Flag heavy resources and blocking scripts.

### SEO & Metadata
- Validate title/description tags, canonical links, sitemap, and robots.txt.  
- If the domain matches `*-rev.r2ware.app` or `*-rev.r2box.app`, expect robots.txt to block all search engines (e.g. `Disallow: /`). Flag it as an issue only if robots.txt does **not** block crawlers on these domains.  
- Confirm Open Graph and social meta presence.

### Design & Responsiveness
- Capture screenshots at mobile, tablet, and desktop breakpoints.  
- Perform visual regression comparison against design baselines (pixelmatch, webdrivercss).  
- Detect overflow, alignment issues, and layout shifts.

### Functionality
- Verify navigation, links, and forms work without errors.  
- Check integrations (analytics, contact forms, third-party scripts).  
- Report broken links or 404 responses.

### Security & Best Practices
- Check HTTPS redirects, CSP headers, HSTS, and X-Frame-Options.  
- Detect exposed source maps, directories, or debug routes.

---

## Outputs
Produces a structured JSON + optional PDF summary report.

Example:

```json
{
  "site_url": "https://staging.example.com",
  "summary": "QC passed with 2 minor issues.",
  "issues": [
    { "category": "Accessibility", "severity": "medium", "summary": "3 images missing alt text" },
    { "category": "Performance", "severity": "low", "summary": "LCP slightly above 2.5s on mobile" }
  ],
  "recommendations": [
    "Add alt text to hero and banner images.",
    "Defer noncritical JS to improve mobile load speed."
  ],
  "score": {
    "accessibility": 92,
    "performance": 85,
    "seo": 95,
    "usability": 97
  }
}
