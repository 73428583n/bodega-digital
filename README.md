# bodega-digital
Tu bodega de confianza, ahora digital
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Bodega Digital - Compra productos frescos online con entrega en 30 minutos. Lima Norte.">
    <meta name="keywords" content="bodega digital, compra online, delivery, Lima">
    <title>Bodega Digital - Tu bodega de confianza, ahora digital</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #667eea;
            --secondary: #764ba2;
            --accent: #25D366;
            --dark: #1a1a1a;
            --light: #f8f9fa;
            --border: #e9ecef;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #333;
            line-height: 1.6;
        }

        /* NAVEGACIÓN */
        nav {
            background: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        }

        nav .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            color: var(--primary);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 2rem;
        }

        nav a {
            color: #333;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--primary);
        }

        @media (max-width: 768px) {
            nav ul {
                display: none;
            }
        }

        /* CONTENEDOR */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* HERO */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            padding: 80px 20px;
            text-align: center;
        }

        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .hero p {
            font-size: 20px;
            margin-bottom: 40px;
            opacity: 0.95;
        }

        .btn {
            display: inline-block;
            padding: 14px 32px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            font-size: 16px;
        }

        .btn-primary {
            background: white;
            color: var(--primary);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 16px rgba(0,0,0,0.2);
        }

        .btn-secondary {
            background: var(--accent);
            color: white;
            margin-left: 15px;
        }

        .btn-secondary:hover {
            background: #1cad51;
            transform: translateY(-2px);
        }

        @media (max-width: 600px) {
            .hero h1 {
                font-size: 32px;
            }

            .hero p {
                font-size: 18px;
            }

            .btn-secondary {
                display: block;
                margin: 15px 0 0 0;
            }
        }

        /* BENEFICIOS */
        .benefits {
            padding: 80px 20px;
            background: var(--light);
        }

        .benefits h2 {
            text-align: center;
            font-size: 36px;
            margin-bottom: 60px;
            color: var(--primary);
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 30px;
        }

        .benefit-card {
            background: white;
            padding: 40px 30px;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            transition: transform 0.3s ease;
        }

        .benefit-card:hover {
            transform: translateY(-8px);
        }

        .benefit-icon {
            font-size: 48px;
            margin-bottom: 20px;
            color: var(--primary);
        }

        .benefit-card h3 {
            font-size: 20px;
            margin-bottom: 15px;
            color: var(--primary);
        }

        .benefit-card p {
            color: #666;
            font-size: 15px;
        }

        @media (max-width: 768px) {
            .benefits-grid {
                grid-template-columns: 1fr;
            }
        }

        /* CÓMO FUNCIONA */
        .how-it-works {
            padding: 80px 20px;
        }

        .how-it-works h2 {
            text-align: center;
            font-size: 36px;
            margin-bottom: 60px;
            color: var(--primary);
        }

        .steps {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 20px;
        }

        .step {
            text-align: center;
        }

        .step-number {
            width: 60px;
            height: 60px;
            background: var(--primary);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            font-weight: 700;
            margin: 0 auto 20px;
        }

        .step h3 {
            font-size: 18px;
            margin-bottom: 15px;
            color: var(--primary);
        }

        .step p {
            color: #666;
            font-size: 14px;
        }

        @media (max-width: 768px) {
            .steps {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        /* CATÁLOGO */
        .catalog {
            padding: 80px 20px;
            background: var(--light);
        }

        .catalog h2 {
            text-align: center;
            font-size: 36px;
            margin-bottom: 60px;
            color: var(--primary);
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
            gap: 20px;
        }

        .product-card {
            background: white;
            border-radius: 12px;
            padding: 20px;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }

        .product-card:hover {
            border-color: var(--primary);
            transform: translateY(-5px);
        }

        .product-emoji {
            font-size: 48px;
            margin-bottom: 15px;
        }

        .product-name {
            font-weight: 600;
            color: #333;
            margin-bottom: 10px;
            font-size: 16px;
        }

        .product-price {
            color: var(--accent);
            font-size: 20px;
            font-weight: 700;
        }

        /* VALIDACIÓN */
        .validation {
            padding: 80px 20px;
        }

        .validation h2 {
            text-align: center;
            font-size: 36px;
            margin-bottom: 20px;
            color: var(--primary);
        }

        .validation p {
            text-align: center;
            color: #666;
            margin-bottom: 40px;
            font-size: 16px;
        }

        .form-container {
            max-width: 600px;
            margin: 0 auto;
            background: white;
            padding: 40px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            margin-bottom: 10px;
            font-weight: 600;
            color: #333;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid var(--border);
            border-radius: 8px;
            font-family: inherit;
            font-size: 14px;
            transition: border-color 0.3s;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 100px;
        }

        .form-group button {
            width: 100%;
            background: var(--primary);
            color: white;
            padding: 14px;
            font-weight: 600;
            cursor: pointer;
            font-size: 16px;
        }

        .form-group button:hover {
            background: var(--secondary);
            transform: translateY(-2px);
        }

        /* FOOTER */
        footer {
            background: var(--dark);
            color: white;
            padding: 40px 20px;
            text-align: center;
        }

        footer p {
            margin-bottom: 10px;
            font-size: 14px;
        }

        /* BOTÓN FLOTANTE WHATSAPP */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: var(--accent);
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            text-decoration: none;
            box-shadow: 0 4px 12px rgba(37, 211, 102, 0.4);
            transition: all 0.3s ease;
            z-index: 50;
        }

        .whatsapp-float:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 16px rgba(37, 211, 102, 0.6);
        }

        @media (max-width: 600px) {
            .whatsapp-float {
                bottom: 20px;
                right: 20px;
                width: 55px;
                height: 55px;
                font-size: 24px;
            }
        }

        /* ESTADÍSTICAS */
        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin: 60px 0;
        }

        .stat-box {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            padding: 30px;
            border-radius: 12px;
            text-align: center;
        }

        .stat-number {
            font-size: 32px;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .stat-label {
            font-size: 14px;
            opacity: 0.9;
        }

        @media (max-width: 768px) {
            .stats {
                grid-template-columns: 1fr;
            }
        }

        /* ANIMACIONES */
        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .section {
            animation: slideUp 0.6s ease-out;
        }
    </style>
</head>
<body>
    <!-- NAVEGACIÓN -->
    <nav>
        <div class="container">
            <div class="logo">
                🏪 Bodega Digital
            </div>
            <ul>
                <li><a href="#inicio">Inicio</a></li>
                <li><a href="#catalogo">Catálogo</a></li>
                <li><a href="#contacto">Contacto</a></li>
            </ul>
        </div>
    </nav>

    <!-- HERO -->
    <section class="hero section" id="inicio">
        <div class="container">
            <h1>Tu bodega de confianza, ahora digital</h1>
            <p>Compras rápidas, delivery en 30 minutos y pagos modernos</p>
            <a href="#catalogo" class="btn btn-primary">Ver Catálogo</a>
            <a href="https://wa.me/51967337998?text=Hola,%20me%20interesa%20conocer%20la%20Bodega%20Digital" target="_blank" class="btn btn-secondary">
                Hacer Pedido por WhatsApp
            </a>
        </div>
    </section>

    <!-- BENEFICIOS -->
    <section class="benefits section">
        <div class="container">
            <h2>¿Por qué elegirnos?</h2>
            <div class="benefits-grid">
                <div class="benefit-card">
                    <div class="benefit-icon">⏱️</div>
                    <h3>Entrega Rápida</h3>
                    <p>30 minutos garantizados en tu zona. Sin esperas innecesarias.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">💳</div>
                    <h3>Pagos Seguros</h3>
                    <p>Yape, Plin, tarjeta, transferencia o efectivo. Elige tu forma.</p>
                </div>
                <div class="benefit-card">
                    <div class="benefit-icon">🤝</div>
                    <h3>Confianza Local</h3>
                    <p>La cercanía y personalización de tu bodega de siempre, digitalizada.</p>
                </div>
            </div>

            <div class="stats">
                <div class="stat-box">
                    <div class="stat-number">78%</div>
                    <div class="stat-label">Clientes compran 3+ veces/semana</div>
                </div>
                <div class="stat-box">
                    <div class="stat-number">30 min</div>
                    <div class="stat-label">Tiempo de entrega promedio</div>
                </div>
                <div class="stat-box">
                    <div class="stat-number">S/ 15-35</div>
                    <div class="stat-label">Gasto promedio por compra</div>
                </div>
            </div>
        </div>
    </section>

    <!-- CÓMO FUNCIONA -->
    <section class="how-it-works section">
        <div class="container">
            <h2>¿Cómo funciona?</h2>
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>Escribe tu pedido</h3>
                    <p>Por WhatsApp o desde nuestro catálogo online</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>Elige tu pago</h3>
                    <p>Digital o efectivo al momento de entrega</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>Confirmación</h3>
                    <p>Te avisamos en 5 minutos si tu pedido está listo</p>
                </div>
                <div class="step">
                    <div class="step-number">4</div>
                    <h3>Entrega</h3>
                    <p>Recibe en 30 minutos en tu puerta</p>
                </div>
            </div>
        </div>
    </section>

    <!-- CATÁLOGO -->
    <section class="catalog section" id="catalogo">
        <div class="container">
            <h2>Nuestro Catálogo</h2>
            <div class="products-grid">
                <div class="product-card">
                    <div class="product-emoji">🍚</div>
                    <div class="product-name">Arroz (1kg)</div>
                    <div class="product-price">S/ 2.50</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🥛</div>
                    <div class="product-name">Leche (1L)</div>
                    <div class="product-price">S/ 3.50</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🍞</div>
                    <div class="product-name">Pan Integral</div>
                    <div class="product-price">S/ 1.50</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🥚</div>
                    <div class="product-name">Huevos (doc)</div>
                    <div class="product-price">S/ 4.00</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🍌</div>
                    <div class="product-name">Plátanos (kg)</div>
                    <div class="product-price">S/ 1.80</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🧂</div>
                    <div class="product-name">Sal Fina</div>
                    <div class="product-price">S/ 1.00</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🥫</div>
                    <div class="product-name">Atún en Lata</div>
                    <div class="product-price">S/ 2.50</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🧈</div>
                    <div class="product-name">Mantequilla</div>
                    <div class="product-price">S/ 3.50</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🧅</div>
                    <div class="product-name">Cebolla (kg)</div>
                    <div class="product-price">S/ 1.50</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🫖</div>
                    <div class="product-name">Azúcar (kg)</div>
                    <div class="product-price">S/ 2.80</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🥤</div>
                    <div class="product-name">Gaseosa (2L)</div>
                    <div class="product-price">S/ 3.50</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🍫</div>
                    <div class="product-name">Chocolate</div>
                    <div class="product-price">S/ 2.00</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🫒</div>
                    <div class="product-name">Aceite Vegetal</div>
                    <div class="product-price">S/ 3.00</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">☕</div>
                    <div class="product-name">Café</div>
                    <div class="product-price">S/ 4.50</div>
                </div>
                <div class="product-card">
                    <div class="product-emoji">🥕</div>
                    <div class="product-name">Verduras Mix</div>
                    <div class="product-price">S/ 5.00</div>
                </div>
            </div>
        </div>
    </section>

    <!-- VALIDACIÓN/CONTACTO -->
    <section class="validation section" id="contacto">
        <div class="container">
            <h2>Cuéntanos tu opinión</h2>
            <p>Ayúdanos a mejorar respondiendo estas preguntas rápidas</p>
            <div class="form-container">
                <form onsubmit="handleFormSubmit(event)">
                    <div class="form-group">
                        <label>¿Te gustaría usar Bodega Digital?</label>
                        <select required>
                            <option value="">-- Selecciona --</option>
                            <option value="si">Sí, definitivamente</option>
                            <option value="posible">Es posible</option>
                            <option value="no">No me interesa</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label>¿Qué tan útil te parece? (1-5)</label>
                        <select required>
                            <option value="">-- Selecciona --</option>
                            <option value="5">Muy útil (5)</option>
                            <option value="4">Útil (4)</option>
                            <option value="3">Neutral (3)</option>
                            <option value="2">Poco útil (2)</option>
                            <option value="1">Nada útil (1)</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label>¿Cuánto pagarías por delivery?</label>
                        <select required>
                            <option value="">-- Selecciona --</option>
                            <option value="menos3">Menos de S/ 3</option>
                            <option value="3a5">S/ 3 a S/ 5</option>
                            <option value="mas5">Más de S/ 5</option>
                            <option value="gratis">No pagaría</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label>Sugerencias o comentarios</label>
                        <textarea placeholder="Cuéntanos qué te gustaría mejorar..." required></textarea>
                    </div>

                    <div class="form-group">
                        <button type="submit">Enviar mi feedback</button>
                    </div>
                </form>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <p>&copy; 2024 Bodega Digital. Todos los derechos reservados.</p>
        <p>Compra responsable. Apoya el comercio de barrio.</p>
        <p style="font-size: 12px; opacity: 0.7;">Alineado con ODS 8, 9 y 11 | Transformando el comercio de barrio</p>
    </footer>

    <!-- BOTÓN FLOTANTE WHATSAPP -->
    <a href="https://wa.me/51912345678?text=Hola,%20me%20interesa%20conocer%20la%20Bodega%20Digital.%20¿Cuáles%20son%20tus%20promociones?" 
       class="whatsapp-float" 
       target="_blank" 
       title="Contáctanos por WhatsApp">
        <i class="fab fa-whatsapp"></i>
    </a>

    <script>
        function handleFormSubmit(event) {
            event.preventDefault();
            const form = event.target;
            
            const interes = form.children[0].children[1].value;
            const utilidad = form.children[1].children[1].value;
            const precio = form.children[2].children[1].value;
            const sugerencias = form.children[3].children[1].value;

            const mensaje = `📊 FEEDBACK RECIBIDO:\n\n` +
                          `¿Te gustaría usar?: ${interes}\n` +
                          `¿Qué tan útil?: ${utilidad}/5\n` +
                          `¿Precio delivery?: ${precio}\n\n` +
                          `💭 Sugerencias:\n${sugerencias}`;

            const url = `https://wa.me/51912345678?text=${encodeURIComponent(mensaje)}`;
            window.open(url, '_blank');
            
            alert('✅ Tu feedback será enviado por WhatsApp. ¡Gracias!');
            form.reset();
        }
    </script>
</body>
</html>
