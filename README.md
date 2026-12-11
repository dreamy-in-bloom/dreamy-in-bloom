<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dreamy in Bloom | Handmade Velvet Pipe-Cleaner Florals & Keychains</title>
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@400;700&family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
    <!-- FontAwesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --bg-cream: #F6EFE7;
            --bg-white: #FFFFFF;
            --primary-pink: #F2B8C2;
            --primary-pink-soft: #F9E2E6;
            --gold-bronze: #A67B5B;
            --gold-dark: #825E43;
            --velvet-crimson: #8B1E24;
            --sage-green: #3E5C3A;
            --text-dark: #2B241E;
            --text-muted: #61554C;
            --border-soft: #EFE4D6;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: var(--bg-cream);
            color: var(--text-dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        h1, h2, h3, .brand-heading {
            font-family: 'Cinzel Decorative', serif;
            font-weight: 700;
            color: var(--velvet-crimson);
        }

        .accent-font {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            color: var(--gold-bronze);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Announcement Bar */
        .announcement-bar {
            background-color: var(--velvet-crimson);
            color: var(--bg-cream);
            text-align: center;
            padding: 8px 12px;
            font-size: 0.85rem;
            font-weight: 500;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        /* Header */
        header {
            background-color: rgba(246, 239, 231, 0.95);
            backdrop-filter: blur(8px);
            border-bottom: 1px solid var(--border-soft);
            position: sticky;
            top: 0;
            z-index: 1000;
            padding: 16px 0;
            transition: all 0.3s ease;
        }

        .nav-wrapper {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .brand-logo {
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
        }

        .logo-circle {
            width: 48px;
            height: 48px;
            border-radius: 50%;
            background-color: var(--primary-pink-soft);
            border: 2px solid var(--primary-pink);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            color: var(--velvet-crimson);
        }

        .brand-title {
            display: flex;
            flex-direction: column;
        }

        .brand-title span:first-child {
            font-family: 'Cinzel Decorative', serif;
            font-size: 1.25rem;
            font-weight: 700;
            letter-spacing: 1px;
            color: var(--velvet-crimson);
        }

        .brand-title span:last-child {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            font-size: 0.85rem;
            color: var(--gold-bronze);
            letter-spacing: 1.5px;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 32px;
            align-items: center;
        }

        nav a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            font-size: 0.95rem;
            letter-spacing: 0.5px;
            transition: color 0.2s ease;
        }

        nav a:hover {
            color: var(--velvet-crimson);
        }

        .btn-dm {
            background-color: var(--velvet-crimson);
            color: var(--bg-cream);
            padding: 10px 20px;
            border-radius: 30px;
            font-weight: 600;
            font-size: 0.85rem;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            border: none;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            transition: all 0.25s ease;
            text-decoration: none;
        }

        .btn-dm:hover {
            background-color: var(--text-dark);
            color: var(--bg-cream);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(139, 30, 36, 0.2);
        }

        /* Hero Section */
        .hero {
            padding: 80px 0;
            position: relative;
            background: linear-gradient(135deg, #FBF8F4 0%, var(--bg-cream) 100%);
            border-bottom: 1px solid var(--border-soft);
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1.1fr 0.9fr;
            gap: 60px;
            align-items: center;
        }

        .hero-tag {
            display: inline-block;
            background-color: var(--primary-pink-soft);
            color: var(--velvet-crimson);
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            letter-spacing: 1px;
            text-transform: uppercase;
            margin-bottom: 18px;
        }

        .hero h1 {
            font-size: 3rem;
            line-height: 1.2;
            margin-bottom: 20px;
            color: var(--velvet-crimson);
        }

        .hero p {
            font-size: 1.15rem;
            color: var(--text-muted);
            margin-bottom: 30px;
            max-width: 520px;
        }

        .hero-buttons {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
        }

        .btn-secondary {
            background-color: transparent;
            border: 1.5px solid var(--gold-bronze);
            color: var(--gold-dark);
            padding: 12px 24px;
            border-radius: 30px;
            font-weight: 600;
            font-size: 0.9rem;
            text-decoration: none;
            transition: all 0.25s ease;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .btn-secondary:hover {
            background-color: var(--gold-bronze);
            color: var(--bg-cream);
        }

        .hero-visual {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .hero-card {
            background: var(--bg-white);
            padding: 16px;
            border-radius: 24px;
            box-shadow: 0 15px 35px rgba(166, 123, 91, 0.1);
            border: 1px solid var(--border-soft);
            max-width: 440px;
            position: relative;
            z-index: 2;
        }

        .hero-image {
            width: 100%;
            border-radius: 16px;
            display: block;
            object-fit: cover;
            aspect-ratio: 4/3;
            background-color: var(--primary-pink-soft);
        }

        .hero-badge {
            position: absolute;
            bottom: -20px;
            right: -10px;
            background: var(--bg-white);
            padding: 12px 20px;
            border-radius: 16px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.06);
            display: flex;
            align-items: center;
            gap: 10px;
            border: 1px solid var(--border-soft);
            z-index: 3;
        }

        .badge-icon {
            color: var(--primary-pink);
            font-size: 1.25rem;
        }

        /* Products Section */
        .section-header {
            text-align: center;
            max-width: 600px;
            margin: 0 auto 50px auto;
        }

        .section-header h2 {
            font-size: 2.25rem;
            margin-bottom: 12px;
        }

        .section-header p {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            font-size: 1.15rem;
            color: var(--gold-bronze);
        }

        .products {
            padding: 90px 0;
            background-color: var(--bg-white);
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 36px;
        }

        .product-card {
            background-color: var(--bg-cream);
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid var(--border-soft);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            display: flex;
            flex-direction: column;
        }

        .product-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 12px 28px rgba(166, 123, 91, 0.12);
        }

        .product-img-wrapper {
            position: relative;
            padding-top: 100%;
            background-color: #FDFBF8;
            overflow: hidden;
        }

        .product-img-wrapper svg, .product-img-wrapper img {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .product-tag {
            position: absolute;
            top: 16px;
            right: 16px;
            background-color: rgba(255, 255, 255, 0.9);
            color: var(--velvet-crimson);
            padding: 4px 12px;
            border-radius: 12px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            border: 1px solid var(--primary-pink);
        }

        .product-info {
            padding: 24px;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .product-title {
            font-size: 1.3rem;
            margin-bottom: 8px;
            color: var(--text-dark);
        }

        .product-desc {
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 16px;
            flex-grow: 1;
        }

        .product-meta {
            display: flex;
            align-items: center;
            gap: 12px;
            margin-bottom: 20px;
            font-size: 0.8rem;
            color: var(--gold-dark);
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
        }

        .product-meta span {
            display: flex;
            align-items: center;
            gap: 4px;
        }

        .btn-order-select {
            background-color: var(--velvet-crimson);
            color: var(--bg-cream);
            text-align: center;
            padding: 12px;
            border-radius: 12px;
            font-weight: 600;
            font-size: 0.85rem;
            letter-spacing: 0.5px;
            text-decoration: none;
            display: block;
            border: none;
            cursor: pointer;
            transition: background-color 0.2s ease;
        }

        .btn-order-select:hover {
            background-color: var(--text-dark);
        }

        /* Order Section / DM Builder */
        .order-section {
            padding: 90px 0;
            background-color: var(--bg-cream);
            border-top: 1px solid var(--border-soft);
        }

        .order-card {
            background: var(--bg-white);
            border-radius: 28px;
            border: 1px solid var(--border-soft);
            box-shadow: 0 10px 30px rgba(166, 123, 91, 0.08);
            padding: 40px;
            max-width: 840px;
            margin: 0 auto;
        }

        .order-header {
            text-align: center;
            margin-bottom: 32px;
        }

        .order-steps {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-bottom: 36px;
            text-align: center;
        }

        .step {
            padding: 16px;
            border-radius: 16px;
            background-color: var(--bg-cream);
            border: 1px solid var(--border-soft);
        }

        .step-num {
            width: 32px;
            height: 32px;
            border-radius: 50%;
            background-color: var(--velvet-crimson);
            color: var(--bg-cream);
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 12px auto;
            font-weight: 700;
            font-size: 0.9rem;
        }

        .step h4 {
            font-size: 0.95rem;
            margin-bottom: 4px;
            color: var(--text-dark);
        }

        .step p {
            font-size: 0.75rem;
            color: var(--text-muted);
        }

        .builder-form {
            display: grid;
            gap: 20px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        label {
            font-size: 0.85rem;
            font-weight: 600;
            color: var(--text-dark);
            letter-spacing: 0.5px;
        }

        input, select, textarea {
            padding: 12px 16px;
            border-radius: 10px;
            border: 1px solid #D6C7B7;
            background-color: var(--bg-cream);
            font-family: inherit;
            font-size: 0.9rem;
            color: var(--text-dark);
            outline: none;
            transition: border-color 0.2s ease;
        }

        input:focus, select:focus, textarea:focus {
            border-color: var(--velvet-crimson);
        }

        .preview-box {
            background-color: #FAF5EF;
            border: 1px dashed var(--gold-bronze);
            border-radius: 12px;
            padding: 20px;
            margin-top: 10px;
        }

        .preview-title {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--gold-bronze);
            margin-bottom: 10px;
            font-weight: 600;
        }

        .preview-text {
            font-family: monospace;
            font-size: 0.85rem;
            white-space: pre-wrap;
            color: var(--text-dark);
            background-color: var(--bg-white);
            padding: 12px;
            border-radius: 8px;
            border: 1px solid var(--border-soft);
            max-height: 120px;
            overflow-y: auto;
        }

        .builder-actions {
            display: flex;
            gap: 16px;
            margin-top: 10px;
        }

        .btn-copy {
            background-color: var(--gold-bronze);
            color: var(--bg-white);
            padding: 14px 24px;
            border-radius: 30px;
            font-weight: 600;
            border: none;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            flex: 1;
            justify-content: center;
            transition: background-color 0.2s ease;
        }

        .btn-copy:hover {
            background-color: var(--gold-dark);
        }

        .btn-send-dm {
            background-color: var(--velvet-crimson);
            color: var(--bg-cream);
            padding: 14px 24px;
            border-radius: 30px;
            font-weight: 600;
            border: none;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 8px;
            flex: 1.2;
            justify-content: center;
            text-decoration: none;
            transition: background-color 0.2s ease;
        }

        .btn-send-dm:hover {
            background-color: var(--text-dark);
        }

        /* About Section */
        .about {
            padding: 90px 0;
            background-color: var(--bg-white);
        }

        .about-grid {
            display: grid;
            grid-template-columns: 0.9fr 1.1fr;
            gap: 60px;
            align-items: center;
        }

        .about-visual {
            position: relative;
        }

        .about-img-container {
            border-radius: 24px;
            overflow: hidden;
            border: 1px solid var(--border-soft);
            background-color: var(--bg-cream);
            aspect-ratio: 4/5;
        }

        .about-img-container svg {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .about-quote {
            position: absolute;
            bottom: -20px;
            left: 20px;
            right: 20px;
            background: var(--bg-white);
            padding: 20px;
            border-radius: 16px;
            box-shadow: 0 10px 25px rgba(166, 123, 91, 0.1);
            border-left: 4px solid var(--primary-pink);
        }

        .about-quote p {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            font-size: 1rem;
            color: var(--text-dark);
        }

        .about h2 {
            font-size: 2.25rem;
            margin-bottom: 16px;
        }

        .about-story {
            font-size: 1rem;
            color: var(--text-muted);
            margin-bottom: 24px;
        }

        .about-features {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .feat-item {
            display: flex;
            gap: 12px;
            align-items: flex-start;
        }

        .feat-icon {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background-color: var(--primary-pink-soft);
            color: var(--velvet-crimson);
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            font-size: 0.9rem;
        }

        .feat-item h4 {
            font-size: 0.95rem;
            margin-bottom: 4px;
            color: var(--text-dark);
        }

        .feat-item p {
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        /* FAQ Section */
        .faq {
            padding: 80px 0;
            background-color: var(--bg-cream);
            border-top: 1px solid var(--border-soft);
        }

        .faq-accordion {
            max-width: 720px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 14px;
        }

        .faq-item {
            background-color: var(--bg-white);
            border-radius: 12px;
            border: 1px solid var(--border-soft);
            overflow: hidden;
        }

        .faq-trigger {
            width: 100%;
            padding: 18px 24px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: none;
            border: none;
            text-align: left;
            cursor: pointer;
            font-weight: 600;
            font-size: 1rem;
            color: var(--text-dark);
        }

        .faq-trigger i {
            color: var(--gold-bronze);
            transition: transform 0.2s ease;
        }

        .faq-content {
            padding: 0 24px;
            max-height: 0;
            overflow: hidden;
            transition: all 0.25s ease-out;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        .faq-item.active .faq-trigger i {
            transform: rotate(180deg);
        }

        .faq-item.active .faq-content {
            padding: 0 24px 20px 24px;
            max-height: 200px;
        }

        /* Footer */
        footer {
            background-color: var(--text-dark);
            color: var(--bg-cream);
            padding: 60px 0 30px 0;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 1.5fr 1fr 1fr;
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-brand h3 {
            color: var(--primary-pink);
            font-size: 1.5rem;
            margin-bottom: 12px;
        }

        .footer-brand p {
            color: #C8BCB0;
            font-size: 0.9rem;
            max-width: 320px;
            margin-bottom: 20px;
        }

        .social-links {
            display: flex;
            gap: 16px;
        }

        .social-links a {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: rgba(255, 255, 255, 0.08);
            color: var(--bg-cream);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.2s ease;
            text-decoration: none;
        }

        .social-links a:hover {
            background-color: var(--primary-pink);
            color: var(--text-dark);
        }

        .footer-links h4 {
            font-family: 'Cinzel Decorative', serif;
            font-size: 0.95rem;
            margin-bottom: 16px;
            color: var(--primary-pink);
            letter-spacing: 1px;
        }

        .footer-links ul {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .footer-links a {
            color: #C8BCB0;
            text-decoration: none;
            font-size: 0.85rem;
            transition: color 0.2s ease;
        }

        .footer-links a:hover {
            color: var(--primary-pink);
        }

        .footer-bottom {
            border-top: 1px solid rgba(255, 255, 255, 0.08);
            padding-top: 24px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.8rem;
            color: #A29486;
        }

        /* Toast notification */
        .toast {
            position: fixed;
            bottom: 24px;
            right: 24px;
            background-color: var(--text-dark);
            color: var(--bg-cream);
            padding: 12px 24px;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
            font-size: 0.85rem;
            transform: translateY(100px);
            opacity: 0;
            transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            z-index: 2000;
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        /* Responsive Design */
        @media (max-width: 992px) {
            .hero-grid, .about-grid {
                grid-template-columns: 1fr;
                gap: 40px;
                text-align: center;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                margin-left: auto;
                margin-right: auto;
            }

            .hero-buttons {
                justify-content: center;
            }

            .hero-visual {
                order: -1;
            }

            .order-steps {
                grid-template-columns: 1fr;
                gap: 12px;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .footer-grid {
                grid-template-columns: 1fr;
                gap: 30px;
            }
        }

        @media (max-width: 768px) {
            nav {
                display: none;
            }
        }
    </style>
</head>
<body>

    <!-- Announcement Bar -->
    <div class="announcement-bar">
        🌸 Custom Handmade Velvet Florals • DM on Instagram to Order 🌸
    </div>

    <!-- Header -->
    <header>
        <div class="container nav-wrapper">
            <a href="#" class="brand-logo">
                <div class="logo-circle">
                    <i class="fa-solid fa-seedling"></i>
                </div>
                <div class="brand-title">
                    <span>DREAMY IN BLOOM</span>
                    <span>Handmade Velvet Florals & Keepsakes</span>
                </div>
            </a>
            <nav>
                <ul>
                    <li><a href="#shop">Collection</a></li>
                    <li><a href="#about">Our Story</a></li>
                    <li><a href="#how-to-order">How to Order</a></li>
                    <li><a href="#faq">FAQ</a></li>
                    <li><a href="https://instagram.com" target="_blank" class="btn-dm"><i class="fa-brands fa-instagram"></i> DM to Order</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container hero-grid">
            <div class="hero-content">
                <span class="hero-tag">Handcrafted with Love</span>
                <h1>Everlasting Velvet Blooms & Charms</h1>
                <p>Delicate plush velvet pipe-cleaner bouquets, botanical tulip keychains, and pearl-and-ribbon floral keepsakes made entirely by hand.</p>
                <div class="hero-buttons">
                    <a href="#shop" class="btn-dm" style="padding: 14px 28px;">Explore Collection</a>
                    <a href="#how-to-order" class="btn-secondary">How to Order <i class="fa-solid fa-arrow-right"></i></a>
                </div>
            </div>
            <div class="hero-visual">
                <div class="hero-card">
                    <!-- SVG illustration placeholder in brand style -->
                    <svg viewBox="0 0 400 300" class="hero-image" style="background: #F6EFE7;">
                        <defs>
                            <linearGradient id="warmGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                                <stop offset="0%" stop-color="#FBF8F4" />
                                <stop offset="100%" stop-color="#F2B8C2" stop-opacity="0.2" />
                            </linearGradient>
                        </defs>
                        <rect width="100%" height="100%" fill="url(#warmGrad)"/>
                        <!-- Decorative botanical wreath background -->
                        <circle cx="200" cy="150" r="95" fill="none" stroke="#F2B8C2" stroke-width="1" stroke-dasharray="4 4"/>
                        <!-- Bouquet center -->
                        <g transform="translate(140, 110)">
                            <!-- Red Tulip -->
                            <path d="M40,30 Q30,0 20,30 Q10,30 20,60 Q30,60 40,30 Z" fill="#8B1E24"/>
                            <path d="M60,30 Q70,0 80,30 Q90,30 80,60 Q70,60 60,30 Z" fill="#8B1E24"/>
                            <path d="M50,20 Q60,-15 70,20 Q65,45 50,20 Z" fill="#A8282E"/>
                            <!-- Pink Tulips -->
                            <path d="M15,60 Q-5,35 10,60 Q0,80 20,75 Z" fill="#F2B8C2"/>
                            <path d="M100,50 Q120,25 95,50 Q110,75 90,75 Z" fill="#F2B8C2"/>
                            <!-- Stems & Ribbons -->
                            <path d="M50,45 Q50,110 55,130" stroke="#3E5C3A" stroke-width="4" fill="none"/>
                            <path d="M50,45 Q35,100 45,130" stroke="#3E5C3A" stroke-width="3.5" fill="none"/>
                            <path d="M50,45 Q65,100 65,130" stroke="#3E5C3A" stroke-width="3.5" fill="none"/>
                            <!-- Bow -->
                            <path d="M40,75 Q20,60 40,85 Q50,85 50,75 Q50,85 60,85 Q80,60 60,75" fill="none" stroke="#FFFFFF" stroke-width="4"/>
                            <circle cx="50" cy="75" r="4" fill="#EFE4D6"/>
                        </g>
                        <!-- Tiny brand emblem watermarked -->
                        <text x="200" y="245" text-anchor="middle" font-family="'Cinzel Decorative'" font-size="11" fill="#8B1E24" letter-spacing="2">DREAMY IN BLOOM</text>
                        <text x="200" y="260" text-anchor="middle" font-family="'Cormorant Garamond'" font-size="9" fill="#A67B5B" font-style="italic">Handmade Floral Studio</text>
                    </svg>
                    <div class="hero-badge">
                        <span class="badge-icon">🌸</span>
                        <div>
                            <p style="font-size: 0.75rem; font-weight: 700; color: var(--text-dark);">100% Handcrafted</p>
                            <p style="font-size: 0.65rem; color: var(--text-muted);">Velvet Chenille & Pearls</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="shop" class="products">
        <div class="container">
            <div class="section-header">
                <h2>Our Floral Keepsakes</h2>
                <p>Every piece lovingly twisted, shaped, and wrapped with care</p>
            </div>

            <div class="product-grid">
                <!-- Product 1 -->
                <div class="product-card">
                    <div class="product-img-wrapper">
                        <span class="product-tag">Bestseller</span>
                        <svg viewBox="0 0 300 300">
                            <rect width="100%" height="100%" fill="#FBF8F4"/>
                            <circle cx="150" cy="150" r="110" fill="#F6EFE7"/>
                            <!-- Deep Red Velvet Tulips -->
                            <g transform="translate(100, 70)">
                                <path d="M40,50 Q20,10 40,40 Q60,10 40,50" fill="#8B1E24"/>
                                <path d="M60,60 Q40,20 60,50 Q80,20 60,60" fill="#8B1E24"/>
                                <path d="M40,50 L45,130" stroke="#3E5C3A" stroke-width="4" stroke-linecap="round"/>
                                <path d="M60,60 L55,130" stroke="#3E5C3A" stroke-width="4" stroke-linecap="round"/>
                                <!-- White Bow -->
                                <path d="M35,90 Q15,75 45,95 Q55,95 50,90 Q55,95 70,95 Q85,75 65,90" fill="none" stroke="#FFFFFF" stroke-width="3"/>
                                <!-- Pearls -->
                                <circle cx="50" cy="90" r="3" fill="#FFF"/>
                                <circle cx="48" cy="100" r="2.5" fill="#FFF"/>
                                <circle cx="47" cy="110" r="2.5" fill="#FFF"/>
                                <circle cx="46" cy="120" r="2.5" fill="#FFF"/>
                                <!-- Keychain Ring -->
                                <circle cx="50" cy="30" r="10" fill="none" stroke="#A67B5B" stroke-width="2"/>
                            </g>
                        </svg>
                    </div>
                    <div class="product-info">
                        <h3 class="product-title">Red Velvet Tulip Pearl Keychain</h3>
                        <p class="product-desc">Deep crimson velvet pipe-cleaner tulips paired with white satin ribbon bows and dainty dangling pearl bead strands on gold hardware.</p>
                        <div class="product-meta">
                            <span><i class="fa-solid fa-heart"></i> Velvet Pipe-cleaner</span>
                            <span><i class="fa-solid fa-gift"></i> Satin & Pearls</span>
                        </div>
                        <button class="btn-order-select" onclick="selectProduct('Red Velvet Tulip Pearl Keychain')">Order via DM</button>
                    </div>
                </div>

                <!-- Product 2 -->
                <div class="product-card">
                    <div class="product-img-wrapper">
                        <span class="product-tag">New Release</span>
                        <svg viewBox="0 0 300 300">
                            <rect width="100%" height="100%" fill="#FBF8F4"/>
                            <circle cx="150" cy="150" r="110" fill="#F6EFE7"/>
                            <!-- Pink Tulip Bouquet -->
                            <g transform="translate(90, 70)">
                                <path d="M40,50 Q20,15 40,45 Q60,15 40,50" fill="#F2B8C2"/>
                                <path d="M65,55 Q50,20 65,50 Q80,20 65,55" fill="#F2B8C2"/>
                                <path d="M50,65 Q35,30 50,60 Q65,30 50,65" fill="#F2B8C2"/>
                                <path d="M40,50 L55,130" stroke="#3E5C3A" stroke-width="4" stroke-linecap="round"/>
                                <path d="M65,55 L55,130" stroke="#3E5C3A" stroke-width="4" stroke-linecap="round"/>
                                <path d="M50,65 L55,130" stroke="#3E5C3A" stroke-width="4" stroke-linecap="round"/>
                                <!-- Ribbon -->
                                <path d="M35,95 Q20,80 45,100 Q55,100 55,95 Q55,100 65,100 Q80,80 65,95" fill="none" stroke="#F2B8C2" stroke-width="3"/>
                                <!-- Keychain -->
                                <circle cx="55" cy="25" r="9" fill="none" stroke="#A67B5B" stroke-width="2"/>
                            </g>
                        </svg>
                    </div>
                    <div class="product-info">
                        <h3 class="product-title">Pink Tulip Bouquet Keychain</h3>
                        <p class="product-desc">Handmade three-tulip mini bouquet keychain in fuzzy blush pink chenille, bundled with a matching green stem bow and central pearl accent.</p>
                        <div class="product-meta">
                            <span><i class="fa-solid fa-heart"></i> Fuzzy Chenille</span>
                            <span><i class="fa-solid fa-gift"></i> Three-Stem Cluster</span>
                        </div>
                        <button class="btn-order-select" onclick="selectProduct('Pink Tulip Bouquet Keychain')">Order via DM</button>
                    </div>
                </div>

                <!-- Product 3 -->
                <div class="product-card">
                    <div class="product-img-wrapper">
                        <span class="product-tag">Deluxe Gift</span>
                        <svg viewBox="0 0 300 300">
                            <rect width="100%" height="100%" fill="#FBF8F4"/>
                            <circle cx="150" cy="150" r="110" fill="#F6EFE7"/>
                            <!-- Crimson & White Lily Bouquet -->
                            <g transform="translate(100, 70)">
                                <path d="M30,45 Q0,10 30,35 Q60,10 30,45" fill="#8B1E24"/>
                                <path d="M65,45 Q35,10 65,35 Q95,10 65,45" fill="#FFFFFF" stroke="#8B1E24" stroke-width="1.5"/>
                                <path d="M50,55 Q20,20 50,45 Q80,20 50,55" fill="#8B1E24"/>
                                <!-- Paper Wrapping -->
                                <path d="M20,70 L50,140 L80,70 Q50,85 20,70" fill="#F2B8C2" opacity="0.8"/>
                                <path d="M10,65 L50,140 L90,65 Q50,75 10,65" fill="#F9E2E6" opacity="0.6"/>
                                <!-- Ribbon -->
                                <path d="M35,100 Q15,90 45,105 Q55,105 50,100 Q55,105 65,105 Q85,90 65,100" fill="none" stroke="#8B1E24" stroke-width="3"/>
                            </g>
                        </svg>
                    </div>
                    <div class="product-info">
                        <h3 class="product-title">Red & White Velvet Lily Bouquet</h3>
                        <p class="product-desc">Crimson and white-tipped velvet pipe-cleaner lilies wrapped in pastel blush and white paper with elegant gold trim and coordinating satin ribbon.</p>
                        <div class="product-meta">
                            <span><i class="fa-solid fa-heart"></i> Bouquet Wrap</span>
                            <span><i class="fa-solid fa-gift"></i> Deluxe Keepsake</span>
                        </div>
                        <button class="btn-order-select" onclick="selectProduct('Red & White Velvet Lily Bouquet')">Order via DM</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- How to Order & DM Builder -->
    <section id="how-to-order" class="order-section">
        <div class="container">
            <div class="order-card">
                <div class="order-header">
                    <h2>How to Order</h2>
                    <p class="accent-font">Since every item is lovingly handmade to order, we accept orders exclusively via Instagram DM!</p>
                </div>

                <div class="order-steps">
                    <div class="step">
                        <div class="step-num">1</div>
                        <h4>Choose Your Favorites</h4>
                        <p>Select from our standard designs or request custom colors.</p>
                    </div>
                    <div class="step">
                        <div class="step-num">2</div>
                        <h4>Build Your Message</h4>
                        <p>Use the form below to create your exact order details.</p>
                    </div>
                    <div class="step">
                        <div class="step-num">3</div>
                        <h4>Send via Instagram DM</h4>
                        <p>Send the message to @dreamy_in_bloom on Instagram to confirm!</p>
                    </div>
                </div>

                <div class="builder-form">
                    <h3 style="font-size: 1.25rem; margin-bottom: 10px; border-bottom: 1px solid var(--border-soft); padding-bottom: 8px;">Instagram DM Message Builder</h3>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label for="item-select">Select Item</label>
                            <select id="item-select" onchange="updateMessage()">
                                <option value="Red Velvet Tulip Pearl Keychain">Red Velvet Tulip Pearl Keychain</option>
                                <option value="Pink Tulip Bouquet Keychain">Pink Tulip Bouquet Keychain</option>
                                <option value="Red & White Velvet Lily Bouquet">Red & White Velvet Lily Bouquet</option>
                                <option value="Custom Floral Bouquet / Gift Set">Custom Floral Bouquet / Gift Set</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="quantity">Quantity</label>
                            <input type="number" id="quantity" min="1" value="1" onchange="updateMessage()" oninput="updateMessage()">
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label for="ribbon-color">Ribbon Preference</label>
                            <select id="ribbon-color" onchange="updateMessage()">
                                <option value="Classic White Satin">Classic White Satin</option>
                                <option value="Blush Pink Ribbon">Blush Pink Ribbon</option>
                                <option value="Crimson Red Ribbon">Crimson Red Ribbon</option>
                                <option value="Sage Green Ribbon">Sage Green Ribbon</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="custom-notes">Custom Notes (Colors, personalization, etc.)</label>
                            <input type="text" id="custom-notes" placeholder="e.g. Please add extra pearls / gift wrapping" oninput="updateMessage()">
                        </div>
                    </div>

                    <div class="preview-box">
                        <div class="preview-title">Your Message Ready to Send:</div>
                        <div class="preview-text" id="message-preview">Hi Dreamy in Bloom! 🌸 I would love to order:
- 1x Red Velvet Tulip Pearl Keychain
- Ribbon: Classic White Satin
Looking forward to ordering!</div>
                    </div>

                    <div class="builder-actions">
                        <button class="btn-copy" onclick="copyMessage()"><i class="fa-regular fa-copy"></i> Copy Message</button>
                        <a href="https://instagram.com" target="_blank" class="btn-send-dm"><i class="fa-brands fa-instagram"></i> Open Instagram to DM</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about">
        <div class="container about-grid">
            <div class="about-visual">
                <div class="about-img-container">
                    <svg viewBox="0 0 350 450">
                        <rect width="100%" height="100%" fill="#F6EFE7"/>
                        <!-- Maker workspace abstract illustration -->
                        <rect x="25" y="25" width="300" height="400" rx="16" fill="#FFFFFF" stroke="#EFE4D6" stroke-width="1.5"/>
                        <!-- Velvet flowers crafting motif -->
                        <g transform="translate(100, 100)">
                            <circle cx="75" cy="120" r="70" fill="#F2B8C2" opacity="0.15"/>
                            <!-- Hand / floral motif -->
                            <path d="M50,60 C40,20 60,10 75,50 C90,10 110,20 100,60" fill="#8B1E24"/>
                            <path d="M60,80 C40,45 60,35 75,70 C90,35 110,45 90,80" fill="#F2B8C2"/>
                            <path d="M75,50 L75,180" stroke="#3E5C3A" stroke-width="5" stroke-linecap="round"/>
                            <path d="M55,100 Q40,90 35,110" stroke="#3E5C3A" stroke-width="3" fill="none"/>
                            <path d="M95,120 Q110,110 115,130" stroke="#3E5C3A" stroke-width="3" fill="none"/>
                            <!-- Pearls strand -->
                            <circle cx="65" cy="150" r="3" fill="#A67B5B"/>
                            <circle cx="70" cy="155" r="3" fill="#A67B5B"/>
                            <circle cx="75" cy="160" r="3" fill="#A67B5B"/>
                            <circle cx="80" cy="165" r="3" fill="#A67B5B"/>
                        </g>
                        <text x="175" y="380" text-anchor="middle" font-family="'Cinzel Decorative'" font-size="12" fill="#8B1E24" letter-spacing="2">MADE BY HAND</text>
                        <text x="175" y="400" text-anchor="middle" font-family="'Cormorant Garamond'" font-size="10" fill="#A67B5B" font-style="italic">Every petal carefully shaped</text>
                    </svg>
                </div>
                <div class="about-quote">
                    <p>"A small maker sharing cozy, heartfelt floral keepsakes that never fade."</p>
                </div>
            </div>
            <div>
                <span class="hero-tag">Behind the Bloom</span>
                <h2>Meet Dreamy in Bloom</h2>
                <p class="about-story">
                    Welcome to our cozy handmade world! <strong>Dreamy in Bloom</strong> was born out of a love for tactile, heartfelt crafts. We specialize in plush velvet pipe-cleaner bouquets, everlasting tulip keychains, and delicate pearl-and-ribbon botanical charms.
                </p>
                <p class="about-story">
                    Every single stem, petal, and leaf is carefully twisted, shaped, and assembled by hand in our home studio. We wrap each order in boutique pastel tissue, satin ribbons, and personalized details so it arrives ready to gift.
                </p>

                <div class="about-features">
                    <div class="feat-item">
                        <div class="feat-icon"><i class="fa-solid fa-hands-holding"></i></div>
                        <div>
                            <h4>100% Handcrafted</h4>
                            <p>Lovingly created stem by stem from high-quality velvet chenille.</p>
                        </div>
                    </div>
                    <div class="feat-item">
                        <div class="feat-icon"><i class="fa-solid fa-gift"></i></div>
                        <div>
                            <h4>Boutique Gift Wrapping</h4>
                            <p>Every piece arrives neatly packed with ribbons and paper tags.</p>
                        </div>
                    </div>
                    <div class="feat-item">
                        <div class="feat-icon"><i class="fa-solid fa-wand-magic-sparkles"></i></div>
                        <div>
                            <h4>Custom Colors</h4>
                            <p>Pick your favorite shades to match bags, keys, or room decor.</p>
                        </div>
                    </div>
                    <div class="feat-item">
                        <div class="feat-icon"><i class="fa-solid fa-envelope-open-text"></i></div>
                        <div>
                            <h4>Personal Touch</h4>
                            <p>Every order is handled directly with you through Instagram DMs.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section id="faq" class="faq">
        <div class="container">
            <div class="section-header">
                <h2>Frequently Asked Questions</h2>
                <p>Have questions? We have answers!</p>
            </div>

            <div class="faq-accordion">
                <div class="faq-item">
                    <button class="faq-trigger" onclick="toggleFaq(this)">
                        How do I place an order?
                        <i class="fa-solid fa-chevron-down"></i>
                    </button>
                    <div class="faq-content">
                        <p>All orders are processed through Instagram DMs! Simply use our DM Builder above, copy your order details, and send a message to @dreamy_in_bloom on Instagram. We'll reply to confirm availability, color options, and payment.</p>
                    </div>
                </div>

                <div class="faq-item">
                    <button class="faq-trigger" onclick="toggleFaq(this)">
                        Can I request custom colors?
                        <i class="fa-solid fa-chevron-down"></i>
                    </button>
                    <div class="faq-content">
                        <p>Yes, absolutely! We love custom requests. You can specify color choices for velvet petals, leaves, ribbons, and wrapping in your DM.</p>
                    </div>
                </div>

                <div class="faq-item">
                    <button class="faq-trigger" onclick="toggleFaq(this)">
                        How long does it take to make?
                        <i class="fa-solid fa-chevron-down"></i>
                    </button>
                    <div class="faq-content">
                        <p>Since every item is handmade from scratch, creation usually takes 3 to 5 business days before dispatch, depending on current order volume.</p>
                    </div>
                </div>

                <div class="faq-item">
                    <button class="faq-trigger" onclick="toggleFaq(this)">
                        Do you ship?
                        <i class="fa-solid fa-chevron-down"></i>
                    </button>
                    <div class="faq-content">
                        <p>Yes! We package every item with extra care in sturdy boutique boxes to ensure your florals arrive in pristine, fluffy condition. Shipping rates will be provided when you DM us with your location.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-brand">
                    <h3>DREAMY IN BLOOM</h3>
                    <p>Handmade velvet pipe-cleaner florals, bouquet keychains, and pearl botanical charms crafted with care.</p>
                    <div class="social-links">
                        <a href="https://instagram.com" target="_blank"><i class="fa-brands fa-instagram"></i></a>
                    </div>
                </div>
                <div class="footer-links">
                    <h4>Explore</h4>
                    <ul>
                        <li><a href="#shop">Our Collection</a></li>
                        <li><a href="#about">Our Story</a></li>
                        <li><a href="#how-to-order">How to Order</a></li>
                        <li><a href="#faq">FAQ</a></li>
                    </ul>
                </div>
                <div class="footer-links">
                    <h4>Order Information</h4>
                    <ul>
                        <li><a href="#how-to-order">Message Builder</a></li>
                        <li><a href="https://instagram.com" target="_blank">Instagram DM Inquiry</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p>© 2026 Dreamy in Bloom. Handcrafted with love.</p>
                <p>Designed for @dreamy_in_bloom</p>
            </div>
        </div>
    </footer>

    <!-- Toast Notification -->
    <div id="toast" class="toast">Message copied to clipboard! Ready to paste in Instagram DM 🌸</div>

    <!-- Script -->
    <script>
        function toggleFaq(button) {
            const item = button.parentElement;
            item.classList.toggle('active');
        }

        function selectProduct(productName) {
            const select = document.getElementById('item-select');
            select.value = productName;
            updateMessage();
            document.getElementById('how-to-order').scrollIntoView({ behavior: 'smooth' });
        }

        function updateMessage() {
            const item = document.getElementById('item-select').value;
            const quantity = document.getElementById('quantity').value;
            const ribbon = document.getElementById('ribbon-color').value;
            const notes = document.getElementById('custom-notes').value.trim();

            let notesStr = notes ? `\n- Notes: ${notes}` : '';

            const previewText = `Hi Dreamy in Bloom! 🌸 I would love to order:
- ${quantity}x ${item}
- Ribbon: ${ribbon}${notesStr}

Looking forward to ordering!`;

            document.getElementById('message-preview').textContent = previewText;
        }

        function copyMessage() {
            const text = document.getElementById('message-preview').textContent;
            navigator.clipboard.writeText(text).then(() => {
                const toast = document.getElementById('toast');
                toast.classList.add('show');
                setTimeout(() => {
                    toast.classList.remove('show');
                }, 3000);
            });
        }
    </script>
</body>
</html><!--
**dreamy-in-bloom/dreamy-in-bloom** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
