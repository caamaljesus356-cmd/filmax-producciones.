<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Filmax Producciones | Jesús Caamal</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --dorado: #d4af37;
            --oscuro: #1a1a1a;
            --crema: #fff9f0;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Playfair Display', serif, Arial; }
        body { background-color: #fff; color: #333; scroll-behavior: smooth; }

        /* Navegación */
        nav { background: white; padding: 1rem 5%; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 1000; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        .logo { font-size: 1.2rem; font-weight: bold; letter-spacing: 2px; color: var(--oscuro); text-transform: uppercase; }
        .nav-links { list-style: none; display: flex; }
        .nav-links li { margin-left: 20px; }
        .nav-links a { color: var(--oscuro); text-decoration: none; font-size: 0.8rem; font-weight: bold; transition: 0.3s; }
        .nav-links a:hover { color: var(--dorado); }

        /* Hero */
        .hero { 
            height: 70vh; 
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), 
                        url('https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=1500&q=80'); 
            background-size: cover; background-position: center;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
            color: white; text-align: center;
        }

        /* Sección de Anuncios / Galería */
        .promo-section { padding: 60px 5%; background: var(--crema); text-align: center; }
        .promo-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; margin-top: 30px; }
        .promo-card img { width: 100%; border-radius: 8px; box-shadow: 0 10px 20px rgba(0,0,0,0.1); transition: 0.3s; }
        .promo-card img:hover { transform: scale(1.03); }

        /* Sección Paquetes */
        .packages { padding: 80px 5%; text-align: center; }
        .packages h2 { font-size: 2.5rem; margin-bottom: 40px; }
        .package-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 30px; }
        .package-item { border: 1px solid #eee; padding: 0; border-radius: 15px; overflow: hidden; background: white; transition: 0.3s; }
        .package-item:hover { box-shadow: 0 15px 30px rgba(0,0,0,0.15); }
        .package-img { width: 100%; height: 350px; object-fit: cover; }
        .package-info { padding: 25px; }
        .price { font-size: 1.8rem; color: var(--dorado); font-weight: bold; margin: 15px 0; }

        /* Contacto */
        .footer-contact { background: var(--oscuro); color: white; padding: 60px 5%; text-align: center; }
        .whatsapp-btn { background: #25d366; color: white; padding: 15px 30px; border-radius: 50px; text-decoration: none; display: inline-block; margin-top: 20px; font-weight: bold; }

        @media (max-width: 768px) { .nav-links { display: none; } }
    </style>
</head>
<body>

    <nav>
        <div class="logo">FILMAX PRODUCCIONES</div>
        <ul class="nav-links">
            <li><a href="#inicio">INICIO</a></li>
            <li><a href="#paquetes">PAQUETES</a></li>
            <li><a href="#contacto">CONTACTO</a></li>
        </ul>
    </nav>

    <header class="hero" id="inicio">
        <h1 style="font-size: 3.5rem; letter-spacing: 5px;">FILMAX</h1>
        <p style="font-size: 1.2rem; text-transform: uppercase; letter-spacing: 3px;">Recuerdos que duran para siempre</p>
    </header>

    <section class="promo-section">
        <h2>Calidad y Profesionalismo</h2>
        <div class="promo-grid">
            <div class="promo-card">
                <img src="https://i.ibb.co/Lzr7Y0P/anuncio-filmax-1.jpg" alt="Anuncio Filmax 1">
            </div>
            <div class="promo-card">
                <img src="https://i.ibb.co/hZ7hXjR/anuncio-filmax-2.jpg" alt="Anuncio Filmax 2">
            </div>
        </div>
    </section>

    <section class="packages" id="paquetes">
        <h2>Nuestros Paquetes de Boda</h2>
        <div class="package-grid">
            
            <div class="package-item">
                <img src="https://i.ibb.co/Xz9kH5R/paquete-basico.jpg" class="package-img" alt="Paquete Básico">
                <div class="package-info">
                    <h3>PAQUETE BÁSICO</h3>
                    <ul style="list-style: none; font-size: 0.9rem; color: #666; margin: 15px 0; text-align: left;">
                        <li><i class="fas fa-check"></i> Grabación de todo el evento</li>
                        <li><i class="fas fa-check"></i> 100 fotos impresas (4x)</li>
                        <li><i class="fas fa-check"></i> Cuadro 40x50 cm con marco</li>
                    </ul>
                    <div class="price">$5,300 PESOS</div>
                </div>
            </div>

            <div class="package-item" style="border: 2px solid var(--dorado);">
                <img src="https://i.ibb.co/VvzK8qV/pauqete-plata.jpg" class="package-img" alt="Paquete Plata">
                <div class="package-info">
                    <h3>PAQUETE PLATA</h3>
                    <ul style="list-style: none; font-size: 0.9rem; color: #666; margin: 15px 0; text-align: left;">
                        <li><i class="fas fa-check"></i> Grabación de todo el evento</li>
                        <li><i class="fas fa-check"></i> 150 fotos impresas (4x)</li>
                        <li><i class="fas fa-check"></i> Cuadro 50x60 cm con marco</li>
                        <li><i class="fas fa-check"></i> Photobook de 50 páginas</li>
                    </ul>
                    <div class="price">$6,500 PESOS</div>
                </div>
            </div>

            <div class="package-item">
                <img src="https://i.ibb.co/LzXfVvC/Paquete-Oro.jpg" class="package-img" alt="Paquete Oro">
                <div class="package-info">
                    <h3>PAQUETE ORO</h3>
                    <ul style="list-style: none; font-size: 0.9rem; color: #666; margin: 15px 0; text-align: left;">
                        <li><i class="fas fa-check"></i> Grabación de todo el evento</li>
                        <li><i class="fas fa-check"></i> 200 fotos impresas (4x)</li>
                        <li><i class="fas fa-check"></i> Cuadro 50x60 cm con marco</li>
                        <li><i class="fas fa-check"></i> Photobook de 100 páginas</li>
                    </ul>
                    <div class="price">$7,900 PESOS</div>
                </div>
            </div>

        </div>
    </section>

    <section class="footer-contact" id="contacto">
        <h2>Reserva tu fecha hoy mismo</h2>
        <p style="margin: 15px 0;">Responsable: Sr. Jesús Caamal</p>
        <p><i class="fas fa-envelope"></i> caamaljesus356@gmail.com</p>
        <p style="font-size: 1.5rem; margin-top: 10px;"><i class="fas fa-phone"></i> 999 903 7362</p>
        
        <a href="https://wa.me/529999037362" class="whatsapp-btn">
            <i class="fab fa-whatsapp"></i> AGENDAR POR WHATSAPP
        </a>
    </section>

    <footer style="padding: 20px; text-align: center; background: #000; color: #444; font-size: 0.8rem;">
        &copy; 2026 Filmax Producciones - Mérida, Yucatán.
    </footer>

</body>
</html>
