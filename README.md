<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bootstrap Navbar</title>

  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">

  <!-- Custom CSS -->
  <link rel="stylesheet" href="custom.css">
</head>
<body>

<header>
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark sticky-top p-4">
    <div class="container">

      <!-- Mobile toggle -->
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mainNav">
        <span class="navbar-toggler-icon"></span>
      </button>

      <!-- Center menu -->
      <div class="collapse navbar-collapse justify-content-center" id="mainNav">
        <ul class="navbar-nav gap-3">
          <li class="nav-item"><a class="nav-link " href="#">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="#">About Us</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Services</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Projects</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Programs</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Blogs</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Leadership</a></li>
          <li class="nav-item"><a class="nav-link" href="#">Contact Us</a></li>
        </ul>
      </div>

    </div>
  </nav>
</header>
<!-- HERO SECTION -->
<section class="hero-section d-flex align-items-center p-5 bg-primary">
  <div class="container text-center text-black">
    <h1 class="fw-bold display-5">Welcome to Our Organization</h1>
    <p class="mt-3 mb-4">
      Building leadership, innovation and global collaboration.
    </p>
    <a href="#" class="btn btn-warning btn-lg">Get Started</a>
  </div>
</section>
<!-- ABOUT US SECTION -->
<section class="py-5 bg-light">
  <div class="container">
    
    <div class="row align-items-center">
      
      <!-- Left content -->
      <div class="col-lg-6 mb-4 mb-lg-0">
        <h2 class="fw-bold mb-3">About Us</h2>
        <p class="text-muted">
          We are a community-driven organization focused on leadership, innovation
          and global collaboration. Our mission is to empower individuals through
          meaningful programs and real-world exposure.
        </p>
        <p class="text-muted">
          With a strong network of professionals and institutions, we create
          opportunities that inspire growth and excellence.
        </p>
        <a href="#" class="btn btn-dark mt-3">Learn More</a>
      </div>

      <!-- Right image -->
      <div class="col-lg-6 text-center">
        <img src="our philosophy image_pixel size _ 1349 x 1059.jpg" class="img-fluid rounded" alt="About Us">
      </div>

    </div>

  </div>
</section>
<!-- SERVICES SECTION -->
<section class="py-5 bg-danger">
  <div class="container">

    <!-- Section title -->
    <div class="text-center mb-5">
      <h2 class="fw-bold">Our Services</h2>
      <p class="text-dark">
        We deliver community-focused services designed to uplift lives, strengthen
        institutions, and create sustainable growth opportunities.
      </p>
    </div>

    <!-- Services cards -->
    <div class="row g-4">

      <!-- Service 1 -->
      <div class="col-md-6 col-lg-3">
        <div class="card h-100 p-4">
          <h5 class="fw-semibold mb-3">Daily Food Service</h5>
          <p class="text-muted">
            We provide consistent daily food support to individuals and families
            facing food insecurity, ensuring access to nutritious meals.
          </p>
          <p class="text-muted">
            Our initiatives focus on dignity, sustainability, and community
            participation to address hunger at the grassroots level.
          </p>
        </div>
      </div>

      <!-- Service 2 -->
      <div class="col-md-6 col-lg-3">
        <div class="card h-100 p-4">
          <h5 class="fw-semibold mb-3">Health Care & Emergency</h5>
          <p class="text-muted">
            We facilitate access to essential health care services, emergency
            response, and medical assistance for those in need.
          </p>
          <p class="text-muted">
            From preventive care to crisis support, our programs prioritize timely
            intervention and community well-being.
          </p>
        </div>
      </div>

      <!-- Service 3 -->
      <div class="col-md-6 col-lg-3">
        <div class="card h-100 p-4">
          <h5 class="fw-semibold mb-3">Education & Scholarships</h5>
          <p class="text-muted">
            We support students through educational initiatives, skill-development
            programs, and scholarship opportunities.
          </p>
          <p class="text-muted">
            Our goal is to remove barriers to learning and empower individuals with
            knowledge, confidence, and long-term career prospects.
          </p>
        </div>
      </div>

      <!-- Service 4 -->
      <div class="col-md-6 col-lg-3">
        <div class="card h-100 p-4">
          <h5 class="fw-semibold mb-3">Business Development & Marketing</h5>
          <p class="text-muted">
            We assist entrepreneurs and organizations with business development,
            branding, and marketing strategies.
          </p>
          <p class="text-muted">
            By promoting innovation and market access, we help businesses grow,
            create employment, and contribute to economic development.
          </p>
        </div>
      </div>

    </div>

  </div>
</section>
<!-- WHAT WE DO SECTION -->
<section class="py-5">
  <div class="container">

    <!-- Section title -->
    <div class="text-center mb-5">
      <h2 class="fw-bold">What We Do</h2>
      <p class="fw-bold">
        Our initiatives focus on business growth, global collaboration, and
        meaningful social impact.
      </p>
    </div>

    <div class="row g-4">

      <!-- Item 1 -->
      <div class="col-md-6">
        <div class="p-4 border border-black rounded h-100">
          <h5 class="fw-semibold">Business Networking & Development</h5>
          <p class="text-muted mb-0">
            We connect business owners, importers, exporters, and professionals
            across industries to exchange opportunities, ideas, and resources.
          </p>
        </div>
      </div>

      <!-- Item 2 -->
      <div class="col-md-6">
        <div class="p-4 border border-black rounded h-100">
          <h5 class="fw-semibold">Financial & Trade Support</h5>
          <p class="text-muted mb-0">
            ICFC members gain access to expert guidance in trade finance,
            investment planning, and sustainable business growth.
          </p>
        </div>
      </div>

      <!-- Item 3 -->
      <div class="col-md-6">
        <div class="p-4 border border-black rounded h-100">
          <h5 class="fw-semibold">Humanitarian & Social Service</h5>
          <p class="text-muted mb-0">
            From low-cost housing and food donation drives to educational
            scholarships, we actively support community upliftment.
          </p>
        </div>
      </div>

      <!-- Item 4 -->
      <div class="col-md-6">
        <div class="p-4 border border-black rounded h-100">
          <h5 class="fw-semibold">Global Fellowship & Events</h5>
          <p class="text-muted mb-0">
            Our members participate in regional and international conferences
            that celebrate friendship, collaboration, and leadership.
          </p>
        </div>
      </div>

    </div>

  </div>
</section>
<!-- TESTIMONIAL SECTION -->
<section class="py-5 bg-warning">
  <div class="container">

    <!-- Section title -->
    <div class="text-center mb-5" >
      <h2 class="fw-bold">Our Testimonial</h2>
      <p class="text-muted">
        Hear what our members and partners say about their experience with us.
      </p>
    </div>

    <div class="row align-items-center g-5">

      <!-- Left image -->
      <div class="col-lg-5 text-center">
        <img src="our philosophy image_pixel size _ 1349 x 1059.jpg" 
             class="img-fluid rounded" 
             alt="Testimonial">
      </div>

      <!-- Right content -->
      <div class="col-lg-7">
        <div class="p-4 border border-black rounded">
          <p class="fs-5 text-muted mb-4">
            “Being part of ICFC has opened doors to meaningful collaborations,
            global exposure, and personal growth. The network and support system
            truly empower professionals and entrepreneurs.”
          </p>

          <h5 class="fw-semibold mb-0">Mr. J. Bhalaji</h5>
          <small class="text-muted">
            Global Director – Regional Leadership Council
          </small>
        </div>
      </div>

    </div>

  </div>
</section>





<!-- Bootstrap JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
