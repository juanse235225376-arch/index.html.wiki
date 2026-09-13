# <!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kaelen Wiki - El Nexo Atado</title>
    <style>
        :root {
            --bg-color: #0d0f12;
            --panel-bg: #161a22;
            --accent-blue: #00d2ff;
            --accent-gold: #ffb700;
            --text-color: #e2e8f0;
            --text-muted: #94a3b8;
            --border-color: #2d3748;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }

        /* Encabezado */
        header {
            background-color: var(--panel-bg);
            border-bottom: 2px solid var(--accent-blue);
            padding: 20px;
            text-align: center;
            box-shadow: 0 4px 20px rgba(0, 210, 255, 0.1);
        }

        header h1 {
            margin: 0;
            color: var(--accent-blue);
            font-size: 2.5rem;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        header p {
            margin: 5px 0 0 0;
            color: var(--text-muted);
            font-style: italic;
        }

        /* Menú de Navegación por Pestañas */
        nav {
            display: flex;
            justify-content: center;
            background-color: #11141a;
            border-bottom: 1px solid var(--border-color);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .tab-btn {
            background: none;
            border: none;
            color: var(--text-muted);
            padding: 15px 25px;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .tab-btn:hover {
            color: var(--accent-blue);
            background-color: rgba(0, 210, 255, 0.05);
        }

        .tab-btn.active {
            color: var(--accent-blue);
            border-bottom: 3px solid var(--accent-blue);
            background-color: var(--panel-bg);
        }

        /* Contenedor Principal */
        .container {
            max-width: 1200px;
            margin: 30px auto;
            padding: 0 20px;
            display: grid;
            grid-template-columns: 1fr 350px;
            gap: 30px;
        }

        @media (max-width: 900px) {
            .container {
                grid-template-columns: 1fr;
            }
        }

        /* Secciones de Contenido */
        .wiki-content {
            background-color: var(--panel-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 30px;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        h2 {
            color: var(--accent-blue);
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
            margin-top: 0;
        }

        h3 {
            color: var(--accent-gold);
        }

        /* Tarjeta Lateral (Infobox) */
        .infobox {
            background-color: var(--panel-bg);
            border: 1px solid var(--border-color);
            border-top: 4px solid var(--accent-gold);
            border-radius: 8px;
            padding: 20px;
            align-self: start;
        }

        .infobox h3 {
            text-align: center;
            margin-top: 0;
            color: var(--accent-gold);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .infobox-img {
            width: 100%;
            height: 150px;
            background: linear-gradient(45deg, #1e293b, #0f172a);
            border-radius: 4px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--accent-blue);
            font-weight: bold;
            border: 1px dashed var(--accent-blue);
            margin-bottom: 15px;
        }

        .infobox-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.9rem;
        }

        .infobox-table tr {
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .infobox-table td {
            padding: 8px 4px;
        }

        .infobox-table td:first-child {
            font-weight: bold;
            color: var(--text-muted);
            width: 40%;
        }

        /* Tablas de la Wiki */
        .wiki-table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }

        .wiki-table th, .wiki-table td {
            border: 1px solid var(--border-color);
            padding: 12px;
            text-align: left;
        }

        .wiki-table th {
            background-color: #1a202c;
            color: var(--accent-blue);
        }

        .wiki-table tr:nth-child(even) {
            background-color: rgba(255, 255, 255, 0.02);
        }

        .badge-win {
            background-color: rgba(0, 200, 100, 0.2);
            color: #00ff66;
            padding: 3px 8px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 0.8rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Kaelen Wiki</h1>
        <p>"El universo dicta las reglas, el Filtro las supera por un 1%"</p>
    </header>

    <!-- Menú Interactivo -->
    <nav>
        <button class="tab-btn active" onclick="openTab(event, 'lore')">Lore y Origen</button>
        <button class="tab-btn" onclick="openTab(event, 'poderes')">Omni-Arsenal</button>
        <button class="tab-btn" onclick="openTab(event, 'anime')">Proyecto Anime</button>
        <button class="tab-btn" onclick="openTab(event, 'versus')">Simulación Versus</button>
    </nav>

    <div class="container">
        <!-- Contenido de la Wiki -->
        <main class="wiki-content">
            
            <!-- PESTAÑA 1: LORE -->
            <div id="lore" class="tab-content active">
                <h2>Origen e Historia</h2>
                <p><strong>Kaelen, El Nexo Atado</strong>, nació en el epicentro del <em>Punto de Convergencia Ficcional</em>, un plano abstracto donde todas las dimensiones, mangas, cómics y mitologías escritas por la humanidad colisionan y se registran.</p>
                <h3>El Despertar</h3>
                <p>Al cumplir su ciclo de manifestación, la mente de Kaelen procesó en un microsegundo el infinito de la ficción. Este choque de información cósmica casi fragmenta el tejido de la realidad, obligando a su propia existencia a generar una barrera de contención instintiva autorregulada.</p>
                <h3>La Paradoja de su Existencia</h3>
                <p>Kaelen viaja en silencio por los bordes de los universos. No busca gobernar ni destruir, actúa como un observador neutral que únicamente interactúa cuando una entidad rompe las leyes lógicas del multiverso.</p>
            </div>

            <!-- PESTAÑA 2: PODERES -->
            <div id="poderes" class="tab-content">
                <h2>Clasificación del Omni-Arsenal</h2>
                <p>Kaelen posee de forma nativa absolutamente todos los poderes existentes y por escribir en la historia humana. Para evitar el colapso, estos se dividen en tres estados dinámicos:</p>
                
                <h3>Estados de Energía</h3>
                <ul>
                    <li><strong>Estado Base (Pasivo):</strong> Mantiene bloqueado el 99.9% de su arsenal. Se manifiesta con la fuerza y velocidad de un atleta humano estándar.</li>
                    <li><strong>Filtro Activo (Combate):</strong> El sistema detecta la energía del oponente, asimila sus habilidades y le otorga a Kaelen la misma potencia más una ventaja matemática exacta del 1%.</li>
                    <li><strong>Estado Desatado (Tier 0):</strong> El filtro se rompe intencionalmente. Kaelen recupera el control absoluto de toda la ficción, adquiriendo omnipotencia e inmunidad existencial total.</li>
                </ul>
            </div>

            <!-- PESTAÑA 3: ANIME -->
            <div id="anime" class="tab-content">
                <h2>Adaptación Visual (Proyecto Anime)</h2>
                <p>La serie animada de Kaelen está diseñada bajo un concepto de producción revolucionario: **El estilo de animación cambia según el universo que visita**.</p>
                <h3>Guía de Episodios (Arco del Despertar)</h3>
                <table class="wiki-table">
                    <thead>
                        <tr>
                            <th>Episodio</th>
                            <th>Título</th>
                            <th>Sinopsis Corta</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>01</td>
                            <td>El Velo de Plata</td>
                            <td>Kaelen descubre las pantallas holográficas del Prisma Cósmico y el bloqueo de sus capacidades.</td>
                        </tr>
                        <tr>
                            <td>02</td>
                            <td>El Primer Filtro</td>
                            <td>Un dios menor intenta borrar a Kaelen de la existencia, activando el filtro del 1% por primera vez.</td>
                        </tr>
                        <tr>
                            <td>03</td>
                            <td>Ficción Desbordada</td>
                            <td>Kaelen viaja a una dimensión de anime clásico donde debe emular técnicas de Ki para restaurar el orden.</td>
                        </tr>
                    </tbody>
                </table>
            </div>


