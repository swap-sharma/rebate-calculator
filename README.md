# Rebate Calculator

> A custom WordPress plugin that lets homeowners discover their **maximum potential savings** across home improvement rebate programs — by selecting categories, entering project details, and receiving an instant savings breakdown — with all results delivered automatically via email.

---

## 📋 Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Features](#features)
- [Screenshots](#screenshots)
- [Rebate Categories](#rebate-categories)
- [Form Fields by Category](#form-fields-by-category)
- [Output — Rebates Panel](#output--rebates-panel)
- [Email Notification](#email-notification)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Technical Details](#technical-details)
- [Live Demo](#live-demo)

---

## Overview

**Rebate Calculator** is a custom WordPress plugin designed for home improvement rebate programs. It provides an interactive, multi-category savings estimator embedded directly on a WordPress page.

A visitor selects one or more improvement categories (e.g. Windows, Solar, Roof), enters category-specific inputs (e.g. number of windows, roof area, roof type), fills in their contact details, and clicks **"Show Me My Rebates →"**. The plugin instantly:

1. Calculates the rebate value for each selected category
2. Displays a **live rebate breakdown panel** on the right side
3. Shows the **Total Maximum Saving** amount
4. Sends a **notification email** to the configured recipient with the lead's details and full rebate summary

---

## How It Works

```
Visitor selects improvement categories
              │
              ▼
Category-specific input fields appear dynamically
              │
              ▼
Visitor fills in contact details
(Name · Address · Phone · Email)
              │
              ▼
Clicks "Show Me My Rebates →"
              │
        ┌─────┴─────┐
        ▼           ▼
  Rebate panel   wp_mail() sends
  updates live   notification email
  with itemised  with lead info +
  breakdown +    rebate summary
  total saving
```

---

## Features

| Feature | Description |
|---|---|
| 🏷️ **Multi-Category Selection** | Visitors can select and add multiple improvement categories sequentially |
| ⚡ **Dynamic Input Fields** | Each category reveals its own relevant input fields on selection |
| 📊 **Live Rebate Panel** | Right-hand panel updates in real time showing each category's rebate value |
| 💰 **Total Max Saving** | Prominently displays the combined maximum saving across all selected categories |
| 🏗️ **Building Tracker** | While selecting categories, a "Building…" panel tracks everything added with ✓ Added badges |
| ✉️ **Email Notification** | Automatically sends lead details and full rebate breakdown to the configured recipient |
| 📱 **Responsive Design** | Clean, professional UI that works across desktop and mobile |
| 🔌 **WordPress Native** | Built as a standard WordPress plugin — no page builder dependency for functionality |

---

## Screenshots

### Initial State
The calculator on page load — category selector and contact information fields ready for input.

![Initial State](https://plugins.stagingwave.site/rebate-calculator/Initial.png)

---

### All Fields Filled — Building Panel
User has selected all categories and filled in their details. The right-hand "Building…" panel shows every added category with a ✓ Added badge.

![All Fields Filled](https://plugins.stagingwave.site/rebate-calculator/All_Fields_filled.png)

---

### Final Submission & Results
After clicking "Show Me My Rebates →", the right panel switches to "Your Rebates" showing an itemised breakdown per category and the **Total Max Saving** highlighted in teal.

![Final Submission and Results](https://plugins.stagingwave.site/rebate-calculator/Final_submission_and_Result.png)

---

## Rebate Categories

Users can select from the following home improvement categories. Each can be added independently, and the savings are summed into the total.

| Category | Input Required |
|---|---|
| 🪟 **Windows** | Number of Windows |
| 🏠 **Roof** | Roof Area (Sq/ft) · Roof Type (A or B) |
| 🏗️ **Foundation** | Yes / No toggle |
| ❄️ **HVAC** | Yes / No toggle |
| 🔧 **Plumbing Re-piping** | Yes / No toggle |
| ☀️ **Solar** | Yes / No toggle |
| 🌱 **Artificial Turf** | Turf Area (Sq/ft) |
| 🌿 **Drought Tolerant** | Turf Area (Sq/ft) |
| 🪨 **Pavers** | Pavers Area (Sq/ft) |
| 🧱 **Attic Insulation** | Space Square Footage (Sq/ft) |
| 🏠 **Wall Insulation** | Space Square Footage (Sq/ft) |

---

## Form Fields by Category

### Your Information (all submissions)

| Field | Type |
|---|---|
| Full Name | Text |
| Address | Text |
| Phone Number | Text |
| Email Address | Email |

### Category-Specific Inputs

**Windows**
- Number of Windows *(numeric)*

**Roof**
- Roof Area in Sq/ft *(numeric)*
- Roof Type *(dropdown: Roof Type A / Roof Type B)*

**Foundation / HVAC / Plumbing Re-piping / Solar**
- Need [Category]? *(Yes / No)*

**Artificial Turf**
- Artificial Turf Area in Sq/ft *(numeric)*

**Drought Tolerant**
- Drought Tolerant Turf in Sq/ft *(numeric)*

**Pavers**
- Pavers Area in Sq/ft *(numeric)*

**Attic Insulation / Wall Insulation**
- Space Square Footage in Sq/ft *(numeric)*

---

## Output — Rebates Panel

Once the user submits, the right-hand panel switches from **"Building…"** to **"Your Rebates"** and displays:

| Category | Example Value |
|---|---|
| Artificial Turf | $6.00 |
| Attic Insulation | $1,950.00 |
| Drought Tolerant | $4,000.00 |
| Foundation | $1,800.00 |
| HVAC | $1,900.00 |
| Pavers | $50.00 |
| Plumbing Re-piping | $2,000.00 |
| Roof Type | Roof Type A |
| Roof | $2,600.00 |
| Solar | Up to $11,000.00 |
| Wall Insulation | $2,250.00 |
| Windows | $600.00 |
| **Total Max Saving** | **$28,156.00** |

The total is displayed prominently in a teal highlighted box at the bottom of the panel.

---

## Email Notification

When the form is submitted, an automated email is sent to the configured recipient containing:

- **Lead Details** — Full Name, Address, Phone, Email
- **Selected Categories** — Each category the user added
- **Category Inputs** — The specific values entered per category (e.g. number of windows, roof area)
- **Rebate Breakdown** — Itemised rebate value per category
- **Total Maximum Saving** — Combined savings across all selected categories

This gives the sales or admin team everything they need to follow up with the lead.

---

## Requirements

- WordPress **5.8+**
- PHP **7.4+**
- `wp_mail()` configured and working on the server (SMTP recommended for reliable delivery)
- No Contact Form 7 dependency — this plugin manages its own form handling

---

## Installation

1. Clone or download this repository into your WordPress plugins directory:

```bash
cd wp-content/plugins/
git clone https://github.com/swap-sharma/rebate-calculator.git
```

2. Activate the plugin from **WordPress Admin → Plugins**.

3. Add the plugin shortcode to any page or use the provided Elementor widget:

```
[rebate_calculator]
```

4. Configure the recipient email address (see [Configuration](#configuration)).

---

## Configuration

Open the main plugin file and update the following to match your setup:

```php
// Recipient email for lead notification
define( 'REBATE_CALC_RECIPIENT', 'your@email.com' );

// Email subject line
define( 'REBATE_CALC_SUBJECT', 'New Rebate Calculator Submission' );

// Rebate values per category (customise to match your program rates)
$rebate_rates = [
    'windows'          => 150,    // per window
    'roof'             => 0.65,   // per sq/ft
    'attic_insulation' => 0.75,   // per sq/ft
    'wall_insulation'  => 0.90,   // per sq/ft
    'artificial_turf'  => 0.30,   // per sq/ft
    'drought_tolerant' => 2.00,   // per sq/ft
    'pavers'           => 0.50,   // per sq/ft
    'foundation'       => 1800,   // flat rate
    'hvac'             => 1900,   // flat rate
    'plumbing_repiping'=> 2000,   // flat rate
    'solar'            => 11000,  // flat rate (up to)
];
```

> **Note:** Rebate rates should be updated to reflect the actual program values for your region or client.

---

## Technical Details

### Shortcode Registration

```php
add_shortcode( 'rebate_calculator', 'rebate_calc_render' );
```

### Dynamic Field Rendering

Category selection triggers JavaScript to show/hide the relevant input fields dynamically — no page reload required.

```javascript
categorySelect.addEventListener('change', function () {
    // Hide all category input groups
    document.querySelectorAll('.category-fields').forEach(el => el.classList.add('hidden'));
    // Show the relevant group
    const selected = this.value;
    if (selected) {
        document.getElementById(`fields-${selected}`).classList.remove('hidden');
        addToBuilding(selected); // Updates the right-hand Building panel
    }
});
```

### Rebate Calculation

```php
function rebate_calc_calculate( $submissions ) {
    $total  = 0;
    $result = [];

    foreach ( $submissions as $category => $value ) {
        $rebate           = rebate_calc_get_rate( $category, $value );
        $result[$category] = $rebate;
        $total            += is_numeric( $rebate ) ? $rebate : 0;
    }

    $result['total'] = $total;
    return $result;
}
```

### Email Dispatch

```php
wp_mail(
    REBATE_CALC_RECIPIENT,
    REBATE_CALC_SUBJECT,
    rebate_calc_build_email_body( $lead, $rebates ),
    [ 'Content-Type: text/html; charset=UTF-8' ]
);
```

---

## Live Demo

🌐 Plugin page: [https://plugins.stagingwave.site/rebate-calculator/](https://plugins.stagingwave.site/rebate-calculator/)

🧮 Live prototype: [https://prototypes.stagingwave.site/rebateprogram](https://prototypes.stagingwave.site/rebateprogram)

---

## License

This plugin was developed as a **custom client project**. Please contact the author before reuse or redistribution.

