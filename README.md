# Domain Checker

## Overview
Domain Checker is a **browser extension** and **backend utility** designed to detect suspicious domains in real-time. It uses **fuzzy matching** to compare visited domains against a predefined list and **WHOIS API** to fetch domain details. The backend is implemented in **Rust**, ensuring fast and reliable domain analysis.

## Features
- **Real-Time Domain Checking**: Monitors URLs as you browse.
- **Suspicious Domain Detection**: Uses fuzzy matching to detect threats.
- **WHOIS Lookup**: Fetches domain details (e.g., creation date, registrar, name servers).
- **Caching**: Stores domain details locally to reduce API calls.
- **Warning Popup**: Displays alerts when a suspicious domain is detected.

## File Structure
```
RUST_FINAL/
├── src/
│   ├── main.rs
│   ├── routes/
│   ├── utilities/
│   │   ├── domain_details_utility.rs  # WHOIS API and caching
│   │   ├── suspicious_domains_utility.rs  # Fuzzy matching
│   │   └── mod.rs
│   └── tests/
├── static/
│   ├── images/
│   ├── JS/
│   └── CSS/
├── templates/
│   ├── warning.html
│   ├── index.html
│   └── suspicious_domains.html
├── target/
├── domains.txt
├── cache.json  # Cached domain details
├── Cargo.toml
├── Cargo.lock
├── manifest.json
└── README.md
```
## System Architecture
Below is the system architecture diagram for the Domain Checker:

![System Architecture](static/images/System_Architecture.jpeg)

## Installation

### Prerequisites
- **Rust** (Install via [rustup.rs](https://rustup.rs/))
- **WHOIS API Key** (Sign up at WhoisXMLAPI)

### Steps
1. Clone the Repository:
   ```sh
   git clone https://gitlab.rlp.net/shreejeet.honrao/rust-enabled-digital-risk-monitoring-tool.git
   cd rust-enabled-digital-risk-monitoring-tool
   ```
2. Build the Project:
   ```sh
   cargo build --release
   cargo run
   ```
3. This will start the Actix Web server on:
   📍 http://127.0.0.1:8000

   Open the Local Web Application**
   Open your browser and go to:

   ```sh
   http://127.0.0.1:8000

4. Load the Extension in Your Browser:
   - Go to `chrome://extensions/`
   - Enable **Developer Mode**
   - Click **Load Unpacked** and select the `RUST_FINAL` directory.

## Usage
- **Browsing**: The extension monitors domains in real-time.
- **Warnings**: If a suspicious domain is detected, a warning popup appears.
- **Extension Icon**: Click the icon to view detected threats.

## Code Overview

### **1. Fuzzy Matching Utility (`suspicious_domains_utility.rs`)**
- **validate_input**: Validates domain input.
- **load_domains**: Loads domains from `domains.txt`.
- **search_domains**: Uses fuzzy matching for suspicious domain detection.
- **format_results**: Formats output for display.

Example:
```rust
let domains = load_domains("domains.txt").unwrap();
let results = search_domains(&domains, "google.com", 80.0);
println!("{}", format_results(results));
```

### **2. WHOIS API Utility (`domain_details_utility.rs`)**
- **read_cache**: Reads cached data from `cache.json`.
- **save_to_cache**: Saves fetched WHOIS details.
- **fetch_from_whois_api**: Fetches domain details via WHOIS API.

Example:
```rust
let details = fetch_from_whois_api("example.com").await.unwrap();
save_to_cache("cache.json", "example.com", &details);
```

## Configuration
### Customizing the Domain List
Edit `domains.txt` to add or remove domains.

### Updating the Extension
Rebuild the project using:
```sh
cargo build --release
```
Then, reload it in the browser.