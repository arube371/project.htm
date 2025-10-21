# project.htm
[project.html](https://github.com/user-attachments/files/23030910/project.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Projects - Responsive Personal Portfolio website</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header class="bg-light shadow-sm">
        <nav class="container navbar navbar-expand-lg navbar-light">
            <a class="navbar-brand fw-bold" href="index.html">My Responsive Personal Portfolio Website</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navMain">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navMain">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="index.html">Home</a></li>
                    <li class="nav-item"><a class="nav-link" href="about.html">About</a></li>
                    <li class="nav-item"><a class="nav-link active" href="projects.html">Projects</a></li>
                    <li class="nav-item"><a class="nav-link" href="contact.html">Contact</a></li>
                </ul>
            </div>
        </nav>
    </header>

    <main class="container py-5">
        <h1 class="display-5 mb-4">My Projects</h1>
        
        <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
            <div class="col">
                <div class="card h-100 shadow-sm">
                    <img src="c:\Users\NIRA\Desktop\1ba9e993-3c37-474c-b4ea-fffaeffd6bb2.jpg" class="card-img-top" alt="E-commerce Website">
                    <div class="card-body">
                        <h2 class="card-title h5">E-commerce Website</h2>
                        <p class="card-text">A responsive e-commerce platform built with HTML5, CSS3, and Bootstrap 5.</p>
                        <div class="d-flex gap-2 mb-3">
                            <span class="badge bg-primary">HTML5</span>
                            <span class="badge bg-primary">CSS3</span>
                            <span class="badge bg-primary">Bootstrap</span>
                        </div>
                        <button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#project1Modal">
                        </button>
                    </div>
                </div>
            </div>
            <div class="col">
                <div class="card h-100 shadow-sm">
                    <img src="c:\Users\NIRA\Desktop\1ba9e993-3c37-474c-b4ea-fffaeffd6bb2.jpg" class="card-img-top" alt="Portfolio Website">
                    <div class="card-body">
                        <h2 class="card-title h5">Portfolio Website</h2>
                        <p class="card-text">Personal portfolio website showcasing responsive design and modern UI.</p>
                        <div class="d-flex gap-2 mb-3">
                            <span class="badge bg-primary">HTML5</span>
                            <span class="badge bg-primary">CSS3</span>
                            <span class="badge bg-primary">Bootstrap</span>
                        </div>
                        <button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#project2Modal">
                        </button>
                    </div>
                </div>
            </div>
            <div class="col">
                <div class="card h-100 shadow-sm">
                    <img src="c:\Users\NIRA\Desktop\1ba9e993-3c37-474c-b4ea-fffaeffd6bb2.jpg" class="card-img-top" alt="Blog Template">
                    <div class="card-body">
                        <h2 class="card-title h5">Blog Template</h2>
                        <p class="card-text">A clean and modern blog template with responsive layout.</p>
                        <div class="d-flex gap-2 mb-3">
                            <span class="badge bg-primary">HTML5</span>
                            <span class="badge bg-primary">CSS3</span>
                            <span class="badge bg-primary">Bootstrap</span>
                        </div>
                        <button type="button" class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#project3Modal">
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <div class="modal fade" id="project1Modal" tabindex="-1">
            <div class="modal-dialog modal-lg">
                <div class="modal-content">
                    <div class="modal-header">
                        <h3 class="modal-title h5">E-commerce Website</h3>
                        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                    </div>
                    <div class="modal-body">
                        <div id="project1Carousel" class="carousel slide mb-3">
                            <div class="carousel-inner">
                                <div class="carousel-item active">
                                    <img src="c:\Users\NIRA\Desktop\1ba9e993-3c37-474c-b4ea-fffaeffd6bb2.jpg" class="d-block w-100" alt="Project screenshot 1">
                                </div>
                                <div class="carousel-item">
                                    <img src="c:\Users\NIRA\Desktop\1ba9e993-3c37-474c-b4ea-fffaeffd6bb2.jpg" class="d-block w-100" alt="Project screenshot 2">
                                </div>
                            </div>
                            <button class="carousel-control-prev" type="button" data-bs-target="#project1Carousel" data-bs-slide="prev">
                                <span class="carousel-control-prev-icon"></span>
                            </button>
                            <button class="carousel-control-next" type="button" data-bs-target="#project1Carousel" data-bs-slide="next">
                                <span class="carousel-control-next-icon"></span>
                            </button>
                        </div>
                        <p>Detailed description of the e-commerce website project including features and technologies used.</p>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <footer class="bg-dark text-light py-4">
        <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
            <p class="mb-2 mb-md-0">© <span id="year"></span> Kideganono Lawrence. God Cares.</p>
            <ul class="list-inline mb-0">
                <li class="list-inline-item"><a class="text-light" href="#" aria-label="LinkedIn">LinkedIn</a></li>
                <li class="list-inline-item"><a class="text-light" href="#" aria-label="GitHub">GitHub</a></li>
                <li class="list-inline-item"><a class="text-light" href="contact.html" aria-label="Contact">Contact</a></li>
            </ul>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        document.getElementById('2025').textContent = new Date(October,17).getFullYear(17/10/2025);
    </script>
</body>
</html>
