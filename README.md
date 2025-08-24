# book-store-system
<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.3.1/dist/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css">
    <link rel="stylesheet" href="https://unpkg.com/bootstrap@5.3.3/dist/css/bootstrap.min.css">
<link rel="stylesheet" href="https://unpkg.com/bs-brain@2.0.4/components/contacts/contact-5/assets/css/contact-5.css">


    <title>INTERN PROJECT</title>
    <link rel="stylesheet" href="styles.css"/>
  </head>
  <body>





<!----------------------------------------------------------------------NAVBAR---------------------------------------------------------------------------------------->
<div >
<nav class="navbar navbar-expand-lg " style="background-color: #4A9782;">
  <div class="container-fluid">
    <a class="navbar-brand" href="#">BookStore</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="navbarSupportedContent">
      <ul class="navbar-nav me-auto mb-2 mb-lg-0">
        <li class="nav-item">
          <a class="nav-link active" aria-current="page" href="#" style="color: lightgreen">Home</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#">Sign In</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#about">About Us</a>
        </li>
        <li class="nav-item">
          <a class="nav-link" href="#contact">Contact Us</a>
        </li>
        <li class="nav-item dropdown">
          <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
            Mode
          </a>
          <ul class="dropdown-menu">
            <li><a class="dropdown-item" href="#">Light</a></li>
            <li><a class="dropdown-item" href="#">Dark</a></li>
            <li><hr class="dropdown-divider"></li>
            <li><a class="dropdown-item" href="#">Auto</a></li>
          </ul>
        </li>
        <li class="nav-item">
          <a class="nav-link disabled" aria-disabled="true" style="color: lightgreen" >View Orders</a>
        </li>
      </ul>
      <form class="d-flex" role="search">
        <input class="form-control me-2" type="search" placeholder="Search for books" aria-label="Search" style="background-color: lightgreen;"/>
        <button class="btn btn-outline-success" type="submit" style="background-color: lightgreen;">Search</button>
      </form>
    </div>
  </div>
</nav>




<!------------------------------------------------------------------------------------------------CAROSEL----------------------------------------------------------------------------->

  

  <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Carousel 400px Height</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    #carouselExampleCaptions .carousel-item img {
      height: 400px;       /* Fixed height */
      object-fit: cover;   /* Makes image cover nicely */
    }
  </style>
</head>
<body>
  <div id="carouselExampleCaptions" class="carousel slide">
    <div class="carousel-indicators">
      <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="0" class="active"></button>
      <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="1"></button>
      <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="2"></button>
    </div>
    <div class="carousel-inner">
      <div class="carousel-item active">
        <img src="./carosel1.jpg" class="d-block w-100" alt="...">
        <div class="carousel-caption d-none d-md-block">
          <h5>Get discount on your first order</h5>
          
        </div>
      </div>
      <div class="carousel-item">
        <img src="./carosel2.webp" class="d-block w-100" alt="...">
        <div class="carousel-caption d-none d-md-block">
          <h5>Get Latest Releases</h5>
          
        </div>
      </div>
      <div class="carousel-item">
        <img src="./carosel4.jpg" class="d-block w-100" alt="...">
        <div class="carousel-caption d-none d-md-block">
          <h5>Access to Worldwide books</h5>
          
        </div>
      </div>
    </div>
    <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="prev">
      <span class="carousel-control-prev-icon"></span>
    </button>
    <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="next">
      <span class="carousel-control-next-icon"></span>
    </button>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

<div class="space" ></div>



<!-----------------------------------------------------------------------------POET--------------------------------------------------------------------------------->

<div class="container my-5" style="background-color: #4A9782; border-radius: 10px; padding: 30px;">

  <div class="row text-center">

    <div class="col-lg-4" >
      <img src="./poet1.jpg" class="bd-placeholder-img rounded-circle" width="140" height="140" alt="Image 1" style="border: 4px solid #eae1e1; ">
      <h2 class="fw-normal mt-3"  style="color: lightgreen; font-weight: bold;" >Ruskin Bond</h2>
      <p style="color: lightgreen;"> known for his extensive body of work in English, including novels, short stories, and essays.</p>
      <p><a class="btn btn-secondary" href="#" style="background-color: #0E47;">View details »</a></p>
    </div><!-- /.col-lg-4 -->

    <div class="col-lg-4"  >
      <img src="https://tse2.mm.bing.net/th/id/OIP.HQA999RpTDJC3t87GsDbBAHaHa?pid=Api&P=0&h=180" class="bd-placeholder-img rounded-circle" width="140" height="140" alt="Image 2" style="border: 4px solid #eae1e1;">
      <h2 class="fw-normal mt-3" style="color: lightgreen; font-weight: bold;">Stephan King</h2>
      <p style="color: lightgreen;">American author of horror, fantasy, and other genres.</p>
      <p><a class="btn btn-secondary" href="#" style="background-color: #0E47;">View details »</a></p>
    </div><!-- /.col-lg-4 -->

    <div class="col-lg-4" >
      <img src="http://www.iitk.ac.in/new/images/events/Prof-H-C-Verma.jpeg" class="bd-placeholder-img rounded-circle" width="140" height="140" alt="Image 3" style="border: 4px solid #eae1e1;">
      <h2 class="fw-normal mt-3"  style="color: lightgreen; font-weight: bolder;">HC Verma</h2>
      <p style="color: lightgreen;"> Indian experimental physicist, author and emeritus professor of the Indian Institute of Technology Kanpur.</p>
      <p><a class="btn btn-secondary" href="#" style="background-color: #0E47;">View details »</a></p>
    </div><!-- /.col-lg-4 -->

  </div><!-- /.row -->
</div><!-- /.container -->

<!-----------------------------------------------------------------------------SCENERY----------------------------------------------------------------------------------->

<div class="bg-div">
    
  </div>
<div class="space"></div>
<!------------------------------------------------------------------------------CARDS-------------------------------------------------------------------------------------->


<div class="menu" style="background-color: lightgreen">
    

<div class="card" style="width: 18rem;">
  <img src="./NEVER LIE.webp" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Never Lie</h5>
    <p class="card-text">written by: Fedda McFadden </p>
  </div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item" style="background-color: #FFF4A4; border:  darkolivegreen">Rs. 399.00</li>
    
  </ul>
  <div class="card-body">
    <button href="#" class="card-link">Add To Cart</button>
    <button href="#" class="card-link">View Details</button>
  </div>
</div>

<div class="card" style="width: 18rem;">
  <img src="./ts.webp" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Stars Around My Scars</h5>
    <p class="card-text">Written by : Taylor Swift</p>
  </div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item" style="background-color: #FFF4A4; border:  darkolivegreen">Rs. 1999.00</li>
    
  </ul>
  <div class="card-body">
    <button href="#" class="card-link">Add To Cart</button>
    <button href="#" class="card-link">View Details</button>
  </div>
</div>

<div class="card" style="width: 18rem;">
  <img src="./cwbsa.webp" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Can we be strangers again</h5>
    <p class="card-text">Written by : Shrijeet</p>
  </div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item" style="background-color: #FFF4A4; border:  darkolivegreen">Rs. 399.00</li>
    
  </ul>
  <div class="card-body">
    <button href="#" class="card-link">Add To Cart</button>
    <button href="#" class="card-link">View Details</button>
  </div>
</div>


<div class="card" style="width: 18rem;">
  <img src="./stuti.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">You only live once</h5>
    <p class="card-text">Written by - Stuti Changle</p>
  </div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item" style="background-color: #FFF4A4; border:  darkolivegreen">Rs. 499.00</li>
    
  </ul>
  <div class="card-body">
    <button href="#" class="card-link">Add To Cart</button>
    <button href="#" class="card-link">View Details</button>
  </div>
</div>

</div>


<div class="space3" style="background-color: lightgreen;"></div>

<!-------------------------------------------------------------------------------VIDEO----------------------------------------------------------------------------->

<div id="carouselExample" class="carousel slide" data-bs-ride="carousel">
  <div class="carousel-inner">

    <div class="carousel-item active">
      <video class="d-block w-100" autoplay muted loop controls>
        <source src="./Screen Recording 2025-08-22 130223.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>

    <div class="carousel-item">
      <video class="d-block w-100" autoplay muted loop controls>
        <source src="./Screen Recording 2025-08-22 125532.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>

    <div class="carousel-item">
      <video class="d-block w-100" autoplay muted loop controls>
        <source src="./Screen Recording 2025-08-22 125735.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
    </div>

  </div>

  <button class="carousel-control-prev" type="button" data-bs-target="#carouselExample" data-bs-slide="prev">
<span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Previous</span>
  </button>

  <button class="carousel-control-next" type="button" data-bs-target="#carouselExample" data-bs-slide="next">
    <span class="carousel-control-next-icon" aria-hidden="true"></span>
    <span class="visually-hidden">Next</span>
  </button>
</div>


<!-------------------------------------------------------------------------------MENU2----------------------------------------------------------------------------->

<div class="menu" style="background-color: lightgreen;">
    

<div class="card" style="width: 18rem;">
  <img src="./book4.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">The girl is on fire</h5>
    <p class="card-text">written by: Devashish Sardana </p>
  </div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item" style="background-color: #FFF4A4; border:  darkolivegreen">Rs. 999.00</li>
    
  </ul>
  <div class="card-body">
    <button href="#" class="card-link">Add To Cart</button>
    <button href="#" class="card-link">View Details</button>
  </div>
</div>

<div class="card" style="width: 18rem;">
  <img src="./book5.jpg" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Drowning</h5>
    <p class="card-text">Written by : Nidhi Upadhyay</p>
  </div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item" style="background-color: #FFF4A4; border:  darkolivegreen">Rs. 899.00</li>
    
  </ul>
  <div class="card-body">
    <button href="#" class="card-link">Add To Cart</button>
    <button href="#" class="card-link">View Details</button>
  </div>
</div>

<div class="card" style="width: 18rem;">
  <img src="./book6.webp" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">IKIGAI</h5>
    <p class="card-text">Written by : Hector Garcia</p>
  </div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item" style="background-color: #FFF4A4; border:  darkolivegreen">Rs. 599.00</li>
   
  </ul>
  <div class="card-body">
   <button href="#" class="card-link">Add To Cart</button>
    <button href="#" class="card-link">View Details</button>
  </div>
</div>


<div class="card" style="width: 18rem;">
  <img src="./book8.webp" class="card-img-top" alt="...">
  <div class="card-body">
    <h5 class="card-title">Diwar mein ek ladki rehti thi</h5>
    <p class="card-text">Written by - Stuti Changle</p>
  </div>
  <ul class="list-group list-group-flush">
    <li class="list-group-item" style="background-color: #FFF4A4; border:  darkolivegreen">Rs. 699.00</li>
  </ul>
  <div class="card-body">
    <button href="#" class="card-link">Add To Cart</button>
    <button href="#" class="card-link">View Details</button>
  </div>
</div>

</div>

<div class="space4">

</div>


<!---------------------------------------------------------------VIDEO----------------------------------------------->


<div class="video-div">
  <iframe width="560" height="315"
    src="https://www.youtube.com/embed/4jCpU8zsR_Q"
    title="YouTube video player"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
  </iframe>
</div>



<!---------------------------------------------------CUSTOMISE------------------------------------------------------------>

 <div class="custom">
    <div class="sub-custom">
     </div>
    <div class="center-content">
      <h1>Get your NOTEBOOKS customized<br>with your favourite pictures</h1>
      <input type="file" value="Upload Image" name="image">
    </div>
  </div>
    
  </div>





<div class="space3"></div>
<!---------------------------------------------------------------------------REVIEW-------------------------------------------------------------------->


<div class="reviewsection"> 
  <div class="Rbox">
    <p>"This website is super easy to use and the design looks amazing! I found exactly what I needed within minutes."</p>
    <h5>--Aashish</h5>
  </div> 
  <div class="Rbox">
    <p>"Excellent customer service and smooth navigation. Definitely coming back for more!"</p>
    <h5>--Priya</h5>
  </div> 
  <div class="Rbox">
    <p>"Fast, reliable, and user-friendly. Highly recommend this site to everyone."</p>
      <h5>--Sunidhi</h5>
  </div> 
</div>


<!----------------------------------------------------------------------------ABOUT US----------------------------------------------------------------------------------->


<!-- About 1 - Bootstrap Brain Component -->
<section id="about"" class="py-3 py-md-5" >
  <div class="container">
    <div class="row gy-3 gy-md-4 gy-lg-0 align-items-lg-center">
      <div class="col-12 col-lg-6 col-xl-5">
        <img class="img-fluid rounded" loading="lazy" src="./booklogo.png" alt="About 1">
      </div>
      <div class="col-12 col-lg-6 col-xl-7">
        <div class="row justify-content-xl-center">
          <div class="col-12 col-xl-11">
            <h2 class="mb-3">Who Are We?</h2>
            <p class="lead fs-4 text-secondary mb-3">We help people by making them connected with the books they love from all over the world</p>
            <p class="mb-5">We are a fast-growing company, but we have never lost sight of our core values. We believe in collaboration, innovation, and customer satisfaction. We are always looking for new ways to improve our products and services.</p>
            <div class="row gy-4 gy-md-0 gx-xxl-5X">
              <div class="col-12 col-md-6">
                <div class="d-flex">
                  <div class="me-4 text-primary">
                    <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" fill="currentColor" class="bi bi-gear-fill" viewBox="0 0 16 16">
                      <path d="M9.405 1.05c-.413-1.4-2.397-1.4-2.81 0l-.1.34a1.464 1.464 0 0 1-2.105.872l-.31-.17c-1.283-.698-2.686.705-1.987 1.987l.169.311c.446.82.023 1.841-.872 2.105l-.34.1c-1.4.413-1.4 2.397 0 2.81l.34.1a1.464 1.464 0 0 1 .872 2.105l-.17.31c-.698 1.283.705 2.686 1.987 1.987l.311-.169a1.464 1.464 0 0 1 2.105.872l.1.34c.413 1.4 2.397 1.4 2.81 0l.1-.34a1.464 1.464 0 0 1 2.105-.872l.31.17c1.283.698 2.686-.705 1.987-1.987l-.169-.311a1.464 1.464 0 0 1 .872-2.105l.34-.1c1.4-.413 1.4-2.397 0-2.81l-.34-.1a1.464 1.464 0 0 1-.872-2.105l.17-.31c.698-1.283-.705-2.686-1.987-1.987l-.311.169a1.464 1.464 0 0 1-2.105-.872l-.1-.34zM8 10.93a2.929 2.929 0 1 1 0-5.86 2.929 2.929 0 0 1 0 5.858z" />
                    </svg>
                  </div>
                  <div>
                    <h2 class="h4 mb-3">Versatile Brand</h2>
                    <p class="text-secondary mb-0">We are crafting a digital method that subsists life across all mediums.</p>
                  </div>
                </div>
              </div>
              <div class="col-12 col-md-6">
                <div class="d-flex">
                  <div class="me-4 text-primary">
                    <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" fill="currentColor" class="bi bi-fire" viewBox="0 0 16 16">
                      <path d="M8 16c3.314 0 6-2 6-5.5 0-1.5-.5-4-2.5-6 .25 1.5-1.25 2-1.25 2C11 4 9 .5 6 0c.357 2 .5 4-2 6-1.25 1-2 2.729-2 4.5C2 14 4.686 16 8 16Zm0-1c-1.657 0-3-1-3-2.75 0-.75.25-2 1.25-3C6.125 10 7 10.5 7 10.5c-.375-1.25.5-3.25 2-3.5-.179 1-.25 2 1 3 .625.5 1 1.364 1 2.25C11 14 9.657 15 8 15Z" />
                    </svg>
                  </div>
                  <div>
                    <h2 class="h4 mb-3">Digital Agency</h2>
                    <p class="text-secondary mb-0">We believe in innovation by merging primary with elaborate ideas.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>





<!--------------------------------------------------------------------------------------------CONTACT US------------------------------------------------>



<!-- Contact 5 - Bootstrap Brain Component -->
<section id="contact" class="py-5 py-md-5 py-xl-8" >
  <div class="container">
    <div class="row">
      <div class="col-12 col-md-10 col-lg-8">
        <h3 class="fs-5 mb-2 text-secondary text-uppercase">Contact</h3>
        
      </div>
    </div>
  </div>

  <div class="container">
    <div class="row gy-4 gy-md-5 gy-lg-0 align-items-md-center">
      <div class="col-12 col-lg-6">
        <div class="border overflow-hidden">

          <form action="#!" style="background-color: lightgreen;">
            <div class="row gy-4 gy-xl-5 p-4 p-xl-5">
              <div class="col-12">
                <label for="fullname" class="form-label">Full Name <span class="text-danger">*</span></label>
                <input type="text" class="form-control" id="fullname" name="fullname" value="" required>
              </div>
              <div class="col-12 col-md-6">
                <label for="email" class="form-label">Email <span class="text-danger">*</span></label>
                <div class="input-group">
                  <span class="input-group-text">
                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-envelope" viewBox="0 0 16 16">
                      <path d="M0 4a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2H2a2 2 0 0 1-2-2V4Zm2-1a1 1 0 0 0-1 1v.217l7 4.2 7-4.2V4a1 1 0 0 0-1-1H2Zm13 2.383-4.708 2.825L15 11.105V5.383Zm-.034 6.876-5.64-3.471L8 9.583l-1.326-.795-5.64 3.47A1 1 0 0 0 2 13h12a1 1 0 0 0 .966-.741ZM1 11.105l4.708-2.897L1 5.383v5.722Z" />
                    </svg>
                  </span>
                  <input type="email" class="form-control" id="email" name="email" value="" required>
                </div>
              </div>
              <div class="col-12 col-md-6">
                <label for="phone" class="form-label">Phone Number</label>
                <div class="input-group">
                  <span class="input-group-text">
                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-telephone" viewBox="0 0 16 16">
                      <path d="M3.654 1.328a.678.678 0 0 0-1.015-.063L1.605 2.3c-.483.484-.661 1.169-.45 1.77a17.568 17.568 0 0 0 4.168 6.608 17.569 17.569 0 0 0 6.608 4.168c.601.211 1.286.033 1.77-.45l1.034-1.034a.678.678 0 0 0-.063-1.015l-2.307-1.794a.678.678 0 0 0-.58-.122l-2.19.547a1.745 1.745 0 0 1-1.657-.459L5.482 8.062a1.745 1.745 0 0 1-.46-1.657l.548-2.19a.678.678 0 0 0-.122-.58L3.654 1.328zM1.884.511a1.745 1.745 0 0 1 2.612.163L6.29 2.98c.329.423.445.974.315 1.494l-.547 2.19a.678.678 0 0 0 .178.643l2.457 2.457a.678.678 0 0 0 .644.178l2.189-.547a1.745 1.745 0 0 1 1.494.315l2.306 1.794c.829.645.905 1.87.163 2.611l-1.034 1.034c-.74.74-1.846 1.065-2.877.702a18.634 18.634 0 0 1-7.01-4.42 18.634 18.634 0 0 1-4.42-7.009c-.362-1.03-.037-2.137.703-2.877L1.885.511z" />
                    </svg>
                  </span>
                  <input type="tel" class="form-control" id="phone" name="phone" value="">
                </div>
              </div>
              <div class="col-12">
                <label for="subject" class="form-label">Subject <span class="text-danger">*</span></label>
                <input type="text" class="form-control" id="subject" name="subject" value="" required>
              </div>
              <div class="col-12">
                <label for="message" class="form-label">Message <span class="text-danger">*</span></label>
                <textarea class="form-control" id="message" name="message" rows="3" required></textarea>
              </div>
              <div class="col-12">
                <div class="d-grid">
                  <button class="btn btn-primary btn-lg" type="submit">Send Message</button>
                </div>
              </div>
            </div>
          </form>

        </div>
      </div>
      <div class="col-12 col-lg-6">
        <div class="row justify-content-xl-center">
          <div class="col-12 col-xl-11">
            <div class="mb-4 mb-md-5">
              <div class="mb-3 text-primary">
                <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" fill="currentColor" class="bi bi-geo" viewBox="0 0 16 16">
                  <path fill-rule="evenodd" d="M8 1a3 3 0 1 0 0 6 3 3 0 0 0 0-6zM4 4a4 4 0 1 1 4.5 3.969V13.5a.5.5 0 0 1-1 0V7.97A4 4 0 0 1 4 3.999zm2.493 8.574a.5.5 0 0 1-.411.575c-.712.118-1.28.295-1.655.493a1.319 1.319 0 0 0-.37.265.301.301 0 0 0-.057.09V14l.002.008a.147.147 0 0 0 .016.033.617.617 0 0 0 .145.15c.165.13.435.27.813.395.751.25 1.82.414 3.024.414s2.273-.163 3.024-.414c.378-.126.648-.265.813-.395a.619.619 0 0 0 .146-.15.148.148 0 0 0 .015-.033L12 14v-.004a.301.301 0 0 0-.057-.09 1.318 1.318 0 0 0-.37-.264c-.376-.198-.943-.375-1.655-.493a.5.5 0 1 1 .164-.986c.77.127 1.452.328 1.957.594C12.5 13 13 13.4 13 14c0 .426-.26.752-.544.977-.29.228-.68.413-1.116.558-.878.293-2.059.465-3.34.465-1.281 0-2.462-.172-3.34-.465-.436-.145-.826-.33-1.116-.558C3.26 14.752 3 14.426 3 14c0-.599.5-1 .961-1.243.505-.266 1.187-.467 1.957-.594a.5.5 0 0 1 .575.411z" />
                </svg>
              </div>
              <div>
                <h4 class="mb-2">Office</h4>
                <p class="mb-2">Please visit us to have a discussion.</p>
                <hr class="w-50 mb-3 border-dark-subtle">
                <address class="m-0 text-secondary">8014 Edith Blvd NE, Albuquerque, New York, United States</address>
              </div>
            </div>
            <div class="row mb-sm-4 mb-md-5">
              <div class="col-12 col-sm-6">
                <div class="mb-4 mb-sm-0">
                  <div class="mb-3 text-primary">
                    <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" fill="currentColor" class="bi bi-telephone-outbound" viewBox="0 0 16 16">
                      <path d="M3.654 1.328a.678.678 0 0 0-1.015-.063L1.605 2.3c-.483.484-.661 1.169-.45 1.77a17.568 17.568 0 0 0 4.168 6.608 17.569 17.569 0 0 0 6.608 4.168c.601.211 1.286.033 1.77-.45l1.034-1.034a.678.678 0 0 0-.063-1.015l-2.307-1.794a.678.678 0 0 0-.58-.122l-2.19.547a1.745 1.745 0 0 1-1.657-.459L5.482 8.062a1.745 1.745 0 0 1-.46-1.657l.548-2.19a.678.678 0 0 0-.122-.58L3.654 1.328zM1.884.511a1.745 1.745 0 0 1 2.612.163L6.29 2.98c.329.423.445.974.315 1.494l-.547 2.19a.678.678 0 0 0 .178.643l2.457 2.457a.678.678 0 0 0 .644.178l2.189-.547a1.745 1.745 0 0 1 1.494.315l2.306 1.794c.829.645.905 1.87.163 2.611l-1.034 1.034c-.74.74-1.846 1.065-2.877.702a18.634 18.634 0 0 1-7.01-4.42 18.634 18.634 0 0 1-4.42-7.009c-.362-1.03-.037-2.137.703-2.877L1.885.511zM11 .5a.5.5 0 0 1 .5-.5h4a.5.5 0 0 1 .5.5v4a.5.5 0 0 1-1 0V1.707l-4.146 4.147a.5.5 0 0 1-.708-.708L14.293 1H11.5a.5.5 0 0 1-.5-.5z" />
                    </svg>
                  </div>
                  <div>
                    <h4 class="mb-2">Phone</h4>
                    <p class="mb-2">Please speak with us directly.</p>
                    <hr class="w-75 mb-3 border-dark-subtle">
                    <p class="mb-0">
                      <a class="link-secondary text-decoration-none" href="tel:+15057922430">(505) 792-2430</a>
                    </p>
                  </div>
                </div>
              </div>
              <div class="col-12 col-sm-6">
                <div class="mb-4 mb-sm-0">
                  <div class="mb-3 text-primary">
                    <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" fill="currentColor" class="bi bi-envelope-at" viewBox="0 0 16 16">
                      <path d="M2 2a2 2 0 0 0-2 2v8.01A2 2 0 0 0 2 14h5.5a.5.5 0 0 0 0-1H2a1 1 0 0 1-.966-.741l5.64-3.471L8 9.583l7-4.2V8.5a.5.5 0 0 0 1 0V4a2 2 0 0 0-2-2H2Zm3.708 6.208L1 11.105V5.383l4.708 2.825ZM1 4.217V4a1 1 0 0 1 1-1h12a1 1 0 0 1 1 1v.217l-7 4.2-7-4.2Z" />
                      <path d="M14.247 14.269c1.01 0 1.587-.857 1.587-2.025v-.21C15.834 10.43 14.64 9 12.52 9h-.035C10.42 9 9 10.36 9 12.432v.214C9 14.82 10.438 16 12.358 16h.044c.594 0 1.018-.074 1.237-.175v-.73c-.245.11-.673.18-1.18.18h-.044c-1.334 0-2.571-.788-2.571-2.655v-.157c0-1.657 1.058-2.724 2.64-2.724h.04c1.535 0 2.484 1.05 2.484 2.326v.118c0 .975-.324 1.39-.639 1.39-.232 0-.41-.148-.41-.42v-2.19h-.906v.569h-.03c-.084-.298-.368-.63-.954-.63-.778 0-1.259.555-1.259 1.4v.528c0 .892.49 1.434 1.26 1.434.471 0 .896-.227 1.014-.643h.043c.118.42.617.648 1.12.648Zm-2.453-1.588v-.227c0-.546.227-.791.573-.791.297 0 .572.192.572.708v.367c0 .573-.253.744-.564.744-.354 0-.581-.215-.581-.8Z" />
                    </svg>
                  </div>
                  <div>
                    <h4 class="mb-2">Email</h4>
                    <p class="mb-2">Please write to us directly.</p>
                    <hr class="w-75 mb-3 border-dark-subtle">
                    <p class="mb-0">
                      <a class="link-secondary text-decoration-none" href="mailto:demo@yourdomain.com">demo@yourdomain.com</a>
                    </p>
                  </div>
                </div>
              </div>
            </div>
            <div>
              <div class="mb-3 text-primary">
                <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" fill="currentColor" class="bi bi-alarm" viewBox="0 0 16 16">
                  <path d="M8.5 5.5a.5.5 0 0 0-1 0v3.362l-1.429 2.38a.5.5 0 1 0 .858.515l1.5-2.5A.5.5 0 0 0 8.5 9V5.5z" />
                  <path d="M6.5 0a.5.5 0 0 0 0 1H7v1.07a7.001 7.001 0 0 0-3.273 12.474l-.602.602a.5.5 0 0 0 .707.708l.746-.746A6.97 6.97 0 0 0 8 16a6.97 6.97 0 0 0 3.422-.892l.746.746a.5.5 0 0 0 .707-.708l-.601-.602A7.001 7.001 0 0 0 9 2.07V1h.5a.5.5 0 0 0 0-1h-3zm1.038 3.018a6.093 6.093 0 0 1 .924 0 6 6 0 1 1-.924 0zM0 3.5c0 .753.333 1.429.86 1.887A8.035 8.035 0 0 1 4.387 1.86 2.5 2.5 0 0 0 0 3.5zM13.5 1c-.753 0-1.429.333-1.887.86a8.035 8.035 0 0 1 3.527 3.527A2.5 2.5 0 0 0 13.5 1z" />
                </svg>
              </div>
              <div>
                <h4 class="mb-2">Opening Hours</h4>
                <p class="mb-2">Explore our business opening hours.</p>
                <hr class="w-50 mb-3 border-dark-subtle">
                <div class="d-flex mb-1">
                  <p class="text-secondary fw-bold mb-0 me-5">Mon - Fri</p>
                  <p class="text-secondary mb-0">9am - 5pm</p>
                </div>
                <div class="d-flex">
                  <p class="text-secondary fw-bold mb-0 me-5">Sat - Sun</p>
                  <p class="text-secondary mb-0">9am - 2pm</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>


<!-----------------------------------------------------------------------------------------------------------------FOOTER------------------------------>

<!-- Footer (Full-width) -->
<footer class="text-center text-lg-start text-white" style="background-color: #4A9782;">
  <!-- Grid container -->
  <div class="container p-4 pb-0">
    <!-- Section: Links -->
    <section class="">
      <!--Grid row-->
      <div class="row">
        <!-- About Us -->
        <div class="col-lg-4 col-md-6 mb-4 mb-md-0">
          <h5 class="text-uppercase">AK Bookstore</h5>
          <p style="color: white;">
            AK Bookstore brings you a curated selection of novels, academic books, and children’s literature — delivered to your doorstep with ease.
          </p>
        </div>

        <!-- Navigation -->
        <div class="col-lg-2 col-md-6 mb-4 mb-md-0">
          <h5 class="text-uppercase">Navigation</h5>
          <ul class="list-unstyled mb-0">
            <li><a href="#home" class="text-white">Home</a></li>
            <li><a href="#orders" class="text-white">View Orders</a></li>
            <li><a href="#categories" class="text-white">Categories</a></li>
            <li><a href="#contact" class="text-white">Contact Us</a></li>
          </ul>
        </div>

        <!-- Customer Service -->
        <div class="col-lg-2 col-md-6 mb-4 mb-md-0">
          <h5 class="text-uppercase">Support</h5>
          <ul class="list-unstyled mb-0">
            <li><a href="#faq" class="text-white">FAQ</a></li>
            <li><a href="#shipping" class="text-white">Shipping Info</a></li>
            <li><a href="#returns" class="text-white">Returns</a></li>
            <li><a href="#help" class="text-white">Help Center</a></li>
          </ul>
        </div>

        <!-- Follow Us -->
        <div class="col-lg-4 col-md-6 mb-4 mb-md-0">
          <h5 class="text-uppercase">Follow Us</h5>
          <p>Stay connected for latest updates, offers and recommendations.</p>
          <!-- Social media -->
          <section class="mb-2 text-center">
            <a class="btn btn-outline-light btn-floating m-1" href="#"><i class="bi bi-facebook"></i></a>
            <a class="btn btn-outline-light btn-floating m-1" href="#"><i class="bi bi-twitter-x"></i></a>
            <a class="btn btn-outline-light btn-floating m-1" href="#"><i class="bi bi-instagram"></i></a>
            <a class="btn btn-outline-light btn-floating m-1" href="#"><i class="bi bi-linkedin"></i></a>
            <a class="btn btn-outline-light btn-floating m-1" href="#"><i class="bi bi-github"></i></a>
          </section>
        </div>
      </div>
    </section>

    <hr class="mb-4" />

    <!-- CTA -->
    <section class="">
      <p class="d-flex justify-content-center align-items-center">
        <span class="me-3">New here?</span>
        <button type="button" class="btn btn-outline-light btn-rounded">Sign up!</button>
      </p>
    </section>

    <hr class="mb-4" />
  </div>
  <!-- Grid container -->

  <!-- Copyright -->
  <div class="text-center p-3" style="background-color: rgba(0, 0, 0, 0.2)">
    © 2025 AK Bookstore  
  </div>
</footer>
<!-- End Footer -->





</div>


    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js" integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.14.7/dist/umd/popper.min.js" integrity="sha384-UO2eT0CpHqdSJQ6hJty5KVphtPhzWj9WO1clHTMGa3JDZwrnQq4sF86dIHNDz0W1" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.3.1/dist/js/bootstrap.min.js" integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous"></script>
  </body>
</html>
