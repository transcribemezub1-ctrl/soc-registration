# SOC Registration Management System

Complete registration management system for Shinny of Champions hockey programs. Eliminates manual data entry by automatically syncing WooCommerce purchases with a registration database.

## 🏒 Features

- **Automatic WooCommerce Sync** - Payments instantly create database records
- **Custom Registration Forms** - Customers complete player details at their convenience
- **Admin Dashboard** - View, search, filter, and export all registrations
- **Revenue Tracking** - Track total revenue, coupons used, discount analytics
- **Email Automation** - Automatic registration links and reminder emails
- **Program Management** - Track capacity and registration status for each program
- **Export Capabilities** - Export to CSV/Excel for rosters, WhatsApp, etc.

## 📋 Prerequisites

- Node.js 18+ installed
- Vercel account (free tier works)
- WooCommerce WordPress site
- Email service (Gmail works)

## 🚀 Quick Start

### Step 1: Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone)

1. Click "Deploy" button above
2. Connect your GitHub account
3. Vercel will create a new repository and deploy automatically
4. Wait for deployment to complete (~2 minutes)

### Step 2: Set Up Database

1. In Vercel Dashboard → Storage → Create Database
2. Select "Postgres"
3. Name it "soc-registration"
4. Click "Create"
5. Vercel automatically adds environment variables

### Step 3: Initialize Database Schema

1. In Vercel Dashboard → Storage → soc-registration → Query
2. Copy entire contents of `lib/schema.sql`
3. Paste into query editor
4. Click "Run Query"
5. ✓ Database tables created!

### Step 4: Configure Environment Variables

In Vercel Dashboard → Settings → Environment Variables, add:

**WooCommerce Integration:**
```
WOOCOMMERCE_WEBHOOK_SECRET=your_webhook_secret_here
WOOCOMMERCE_URL=https://yourwordpresssite.com
WOOCOMMERCE_CONSUMER_KEY=ck_...
WOOCOMMERCE_CONSUMER_SECRET=cs_...
```

**Email Configuration:**
```
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
EMAIL_FROM=Shinny of Champions <noreply@shinnyofchampions.com>
```

**Application:**
```
NEXT_PUBLIC_APP_URL=https://your-app.vercel.app
ADMIN_PASSWORD=your_secure_password
```

Save and redeploy.

### Step 5: Connect WooCommerce

#### Create Webhook:

1. WordPress Admin → WooCommerce → Settings → Advanced → Webhooks
2. Click "Add Webhook"
3. Configure:
   - **Name:** SOC Registration Sync
   - **Status:** Active
   - **Topic:** Order completed
   - **Delivery URL:** `https://your-app.vercel.app/api/webhooks/woocommerce`
   - **Secret:** Generate random string (save this!)
   - **API Version:** WP REST API Integration v3
4. Click "Save Webhook"
5. Copy the secret and add to Vercel environment variables as `WOOCOMMERCE_WEBHOOK_SECRET`

#### Create API Key:

1. WordPress Admin → WooCommerce → Settings → Advanced → REST API
2. Click "Add Key"
3. Configure:
   - **Description:** SOC Registration App
   - **User:** [your admin user]
   - **Permissions:** Read
4. Click "Generate API Key"
5. Copy Consumer Key and Consumer Secret
6. Add to Vercel environment variables

### Step 6: Test the Integration

**Test Purchase:**
1. Create a test WooCommerce product for $1
2. Purchase it yourself
3. Check Vercel logs: Functions → webhooks/woocommerce
4. Check database: Storage → Query → `SELECT * FROM registrations;`
5. Check email: Should receive registration link

**Test Registration Form:**
1. Click link in email
2. Fill out form
3. Submit
4. Check database: Registration should show "complete" status
5. Should receive confirmation email

## 📱 How It Works

### Customer Flow

1. **Purchase** → Customer buys program on WooCommerce
2. **Email** → Receives email with unique registration link
3. **Form** → Clicks link, fills out player details (age, skill, jersey, emergency contact)
4. **Confirmation** → Receives confirmation email with program details

### Admin Flow

1. **Automatic Sync** → WooCommerce order creates database record instantly
2. **Dashboard** → View all registrations (complete and incomplete)
3. **Follow-up** → System shows who needs reminders
4. **Export** → Export complete registrations for rosters, emails, etc.

### Data Flow

```
WooCommerce Payment
       ↓
   Webhook fires
       ↓
Database record created (name, email, price, coupon)
       ↓
Email sent with registration link
       ↓
Customer fills form
       ↓
Database record updated (age, skill, jersey, emergency contact)
       ↓
Confirmation email sent
```

## 🗄️ Database Structure

### registrations table
Tracks all purchases and registration details:
- **From WooCommerce:** order_id, name, email, phone, program, price, coupon
- **From Form:** age, skill_level, jersey_size, emergency contacts
- **Status:** incomplete → complete

### programs table
Manages hockey programs:
- Name, capacity, schedule, location, pricing

### email_logs table
Tracks all emails sent for debugging

### webhook_logs table
Logs all WooCommerce webhooks for debugging

## 📊 Admin Dashboard Features

**Overview Stats:**
- Total registrations
- Complete vs incomplete
- Total revenue
- Active programs

**Registration List:**
- Search by name or email
- Filter by status (all/complete/incomplete)
- Filter by program
- Sort by date

**Program Management:**
- View capacity for each program
- Track registration counts
- See revenue per program

**Revenue Analytics:**
- Total collected
- Coupon usage stats
- Discount amounts
- Average price paid

**Export Options:**
- CSV export of all registrations
- Filter before export
- Export complete registrations only

## 🔧 Development

### Local Development

```bash
# Clone repository
git clone https://github.com/yourusername/soc-registration.git
cd soc-registration

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local
# Edit .env.local with your values

# Run development server
npm run dev
```

Open http://localhost:3000

### Project Structure

```
soc-registration/
├── app/
│   ├── api/
│   │   └── webhooks/
│   │       └── woocommerce/
│   │           └── route.ts          # Webhook handler
│   ├── admin/
│   │   └── page.tsx                  # Admin dashboard
│   ├── register/
│   │   └── page.tsx                  # Registration form
│   ├── layout.tsx
│   └── page.tsx
├── lib/
│   ├── db.ts                         # Database queries
│   ├── email.ts                      # Email functions
│   └── schema.sql                    # Database schema
├── package.json
└── README.md
```

## 🛠️ Customization

### Adding New Form Fields

1. Update database schema in `lib/schema.sql`
2. Add field to registration form
3. Update `db.updateRegistrationFromForm()` in `lib/db.ts`

### Changing Email Templates

Edit functions in `lib/email.ts`:
- `sendRegistrationEmail()` - Initial registration link
- `sendReminderEmail()` - Follow-up reminders
- `sendConfirmationEmail()` - Completion confirmation

### Adding New Programs

Insert into database:
```sql
INSERT INTO programs (name, slug, max_spots, base_price, status)
VALUES ('New Program', 'new-program-slug', 25, 150.00, 'active');
```

## 🔒 Security

- **Webhook Verification:** All WooCommerce webhooks verified with HMAC signature
- **Database Queries:** All queries use parameterized statements (SQL injection protection)
- **Environment Variables:** Secrets stored securely in Vercel
- **Admin Auth:** Simple password protection (can be upgraded to NextAuth)

## 🐛 Troubleshooting

### Webhook Not Firing

1. Check Vercel logs: Functions → webhooks/woocommerce
2. Check WooCommerce webhook logs: WooCommerce → Settings → Webhooks → [your webhook] → Delivery
3. Verify URL is correct: `https://your-app.vercel.app/api/webhooks/woocommerce`
4. Verify webhook status is "Active"

### Emails Not Sending

1. Check Vercel logs for email errors
2. Verify EMAIL_* environment variables are correct
3. For Gmail: Make sure you're using an App Password (not regular password)
4. Check email_logs table: `SELECT * FROM email_logs WHERE status = 'failed';`

### Registration Form Not Loading

1. Check token in URL is valid
2. Check database: `SELECT * FROM registrations WHERE registration_token = 'your-token';`
3. Check Vercel logs for errors

### Database Connection Issues

1. Verify all POSTGRES_* environment variables are set
2. Check Vercel Dashboard → Storage → Database is active
3. Redeploy application after adding variables

## 📞 Support

Questions or issues? Contact: info@shinnyofchampions.com

## 📄 License

MIT License - Feel free to modify and use for your hockey programs!

---

Built with ❤️ for Shinny of Champions
