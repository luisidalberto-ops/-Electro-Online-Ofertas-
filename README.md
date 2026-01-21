,# -Electro-Online-Ofertas-
Catalogo
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Catálogo - Para Tu Hogar</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        .product-card { transition: transform 0.3s; border: none; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        .product-card:hover { transform: translateY(-5px); }
        .hero-section { background: #f8f9fa; padding: 60px 0; text-align: center; }
        .btn-buy { background-color: #25d366; color: white; border: none; } /* Color WhatsApp */
    </style>
</head>
<body>

    <header class="hero-section">
        <div class="container">
            <h1 class="display-4 fw-bold">Catálogo de Productos</h1>
            <p class="lead">Las mejores soluciones para tu hogar en un solo lugar.</p>
        </div>
    </header>

    <div class="container my-5">
        <div class="row g-4">
            
            <div class="col-md-4">
                <div class="card h-100 product-card">
                    <img src="tv-lg.jpg" class="card-img-top" alt="Smart TV LG">
                    <div class="card-body text-center">
                        <h5 class="card-title">Smart TV LG UHD 2024</h5>
                        <p class="card-text text-muted">Inteligencia Artificial y resolución 4K.</p>
                        <p class="h5 text-primary">$1,200.00</p>
                        <a href="#" class="btn btn-buy w-100">Consultar por WhatsApp</a>
                    </div>
                </div>
            </div>

            <div class="col-md-4">
                <div class="card h-100 product-card">
                    <img src="bocina-1hora.jpg" class="card-img-top" alt="Bocina 1Hora">
                    <div class="card-body text-center">
                        <h5 class="card-title">Bocina Bluetooth 1Hora</h5>
                        <p class="card-text text-muted">Sonido envolvente para exteriores.</p>
                        <p class="h5 text-primary">$45.00</p>
                        <a href="#" class="btn btn-buy w-100">Consultar por WhatsApp</a>
                    </div>
                </div>
            </div>

            <div class="col-md-4">
                <div class="card h-100 product-card">
                    <img src="bascula-pro.jpg" class="card-img-top" alt="Báscula Digital">
                    <div class="card-body text-center">
                        <h5 class="card-title">Báscula Pro Series</h5>
                        <p class="card-text text-muted">Precisión total para tu negocio.</p>
                        <p class="h5 text-primary">$85.00</p>
                        <a href="#" class="btn btn-buy w-100">Consultar por WhatsApp</a>
                    </div>
                </div>
            </div>

        </div>
    </div>

    <footer class="bg-dark text-white text-center py-4">
        <p>&copy; 2026 Mi Catálogo - Construido con GitHub Pages</p>
    </footer>

</body>
</html>
