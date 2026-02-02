# 🚀 Deployment Checklist for SOC Registration System

Complete this checklist to deploy your registration system to production.

## ☐ Step 1: Vercel Setup (10 minutes)

- [ ] Create Vercel account at vercel.com (if you don't have one)
- [ ] Click "Add New Project"
- [ ] Import your GitHub repository
- [ ] Wait for initial deployment to complete
- [ ] Note your deployment URL: `https://________.vercel.app`

## ☐ Step 2: Database Setup (5 minutes)

- [ ] In Vercel Dashboard → Storage → Create Database
- [ ] Select "Postgres"
- [ ] Name it "soc-registration"
- [ ] Click "Create"
- [ ] Wait for database to be created
- [ ] Vercel automatically adds POSTGRES_* environment variables

## ☐ Step 3: Initialize Database (3 minutes)

- [ ] Go to Vercel Dashboard → Storage → soc-registration → Query
- [ ] Open `lib/schema.sql` in your code
- [ ] Copy entire SQL contents
- [ ] Paste into Vercel query editor
- [ ] Click "Run Query"
- [ ] Verify tables created: Run `SELECT * FROM programs;`
- [ ] Should see 3 default programs

## ☐ Step 4: Configure WooCommerce Webhook (5 minutes)

- [ ] WordPress Admin → WooCommerce → Settings → Advanced → Webhooks
- [ ] Click "Add Webhook"
- [ ] Fill in details:
  - Name: `SOC Registration Sync`
  - Status: `Active`
  - Topic: `Order completed`
  - Delivery URL: `https://your-app.vercel.app/api/webhooks/woocommerce`
  - Secret: Generate random 32-character string
  - API Version: `WP REST API Integration v3`
- [ ] Click "Save Webhook"
- [ ] Copy the secret you generated

## ☐ Step 5: Create WooCommerce API Keys (3 minutes)

- [ ] WordPress Admin → WooCommerce → Settings → Advanced → REST API
- [ ] Click "Add Key"
- [ ] Fill in details:
  - Description: `SOC Registration App`
  - User: [Select your admin user]
  - Permissions: `Read`
- [ ] Click "Generate API Key"
- [ ] **IMPORTANT:** Copy both keys immediately (you can't see them again!)
  - Consumer Key: `ck_...`
  - Consumer Secret: `cs_...`

## ☐ Step 6: Email Configuration (5 minutes)

### If using Gmail:

- [ ] Go to Google Account → Security
- [ ] Enable 2-Factor Authentication (if not already enabled)
- [ ] Search for "App Passwords"
- [ ] Create new app password for "Mail"
- [ ] Copy the 16-character password
- [ ] This is your EMAIL_PASSWORD (not your regular Gmail password!)

### Email details to configure:

- [ ] EMAIL_HOST: `smtp.gmail.com`
- [ ] EMAIL_PORT: `587`
- [ ] EMAIL_USER: Your Gmail address
- [ ] EMAIL_PASSWORD: The app password from above
- [ ] EMAIL_FROM: `Shinny of Champions <noreply@shinnyofchampions.com>`

## ☐ Step 7: Add Environment Variables to Vercel (5 minutes)

- [ ] Vercel Dashboard → Settings → Environment Variables
- [ ] Add each variable for Production, Preview, and Development:

**WooCommerce:**
```
WOOCOMMERCE_WEBHOOK_SECRET=[secret from Step 4]
WOOCOMMERCE_URL=https://yourwordpresssite.com
WOOCOMMERCE_CONSUMER_KEY=[ck_... from Step 5]
WOOCOMMERCE_CONSUMER_SECRET=[cs_... from Step 5]
```

**Email:**
```
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=[app password from Step 6]
EMAIL_FROM=Shinny of Champions <noreply@shinnyofchampions.com>
```

**Application:**
```
NEXT_PUBLIC_APP_URL=https://your-app.vercel.app
ADMIN_PASSWORD=[create strong password]
```

- [ ] Click "Save" for each variable
- [ ] Redeploy application: Deployments → [...] → Redeploy

## ☐ Step 8: Test the Integration (15 minutes)

### Test Webhook:

- [ ] Create test WooCommerce product ($1)
- [ ] Purchase it yourself
- [ ] Check email for registration link (should arrive within 30 seconds)
- [ ] Check Vercel logs: Functions → webhooks/woocommerce
  - Should show 200 success
- [ ] Check database: Query → `SELECT * FROM registrations;`
  - Should see new record with your order

### Test Registration Form:

- [ ] Click registration link from email
- [ ] Should pre-fill name, email, program
- [ ] Fill out remaining fields:
  - Phone number
  - Age
  - Skill level
  - Jersey size
  - Emergency contact
- [ ] Accept waiver
- [ ] Submit form
- [ ] Should see success message
- [ ] Should receive confirmation email
- [ ] Check database: Registration status should be "complete"

### Test Admin Dashboard:

- [ ] Go to `https://your-app.vercel.app/admin`
- [ ] Enter admin password (from Step 7)
- [ ] Should see your test registration
- [ ] Try searching and filtering
- [ ] Click "Export" to test CSV export

## ☐ Step 9: Update WooCommerce Products (5 minutes)

For each hockey program product:

- [ ] Edit product in WooCommerce
- [ ] Scroll to bottom → Product Data → Advanced
- [ ] No redirect needed! System uses email link method
- [ ] Product name should match program name in database

Verify program names match:
- [ ] In database: `SELECT name FROM programs;`
- [ ] In WooCommerce: Product names should match exactly

## ☐ Step 10: Production Verification (10 minutes)

- [ ] Make real purchase (small amount)
- [ ] Verify email arrives within 1 minute
- [ ] Complete registration form
- [ ] Verify confirmation email arrives
- [ ] Check admin dashboard shows new registration
- [ ] Export registration to CSV
- [ ] Delete test orders from database if needed

## ☐ Step 11: Configure Email Reminders (Optional)

If you want automated reminder emails:

- [ ] Set up Vercel Cron Job:
  - Create file: `app/api/cron/reminders/route.ts`
  - Add cron configuration to `vercel.json`
- [ ] Test reminder email manually first
- [ ] Schedule to run daily at 9 AM

## ☐ Step 12: Documentation & Training

- [ ] Bookmark admin dashboard URL
- [ ] Save admin password in password manager
- [ ] Create quick reference guide for yourself
- [ ] Test full customer flow yourself
- [ ] Have someone else test the flow

---

## 🎉 You're Live!

Once all checkboxes are complete, your system is ready for production!

## 📋 Next Steps

1. **Monitor first week:**
   - Check webhook logs daily
   - Verify emails are sending
   - Watch for incomplete registrations

2. **Backup plan:**
   - Keep WPForms as backup for first month
   - Compare data between systems
   - Switch fully once confident

3. **Optimization:**
   - Set up automated reminder emails
   - Customize email templates with your branding
   - Add custom fields if needed

## 🆘 Having Issues?

**Webhook not firing:**
- Check WooCommerce webhook logs
- Verify URL is exactly correct
- Test with WooCommerce "Send Test" button

**Emails not sending:**
- Double-check EMAIL_* variables
- For Gmail, must use App Password
- Check Vercel logs for email errors

**Database connection issues:**
- Redeploy after adding environment variables
- Verify all POSTGRES_* vars are set

**Still stuck?**
- Check Vercel logs: Functions tab
- Check database: Run queries to inspect data
- Review README.md troubleshooting section

---

**Last Updated:** February 2026
**System Version:** 1.0
