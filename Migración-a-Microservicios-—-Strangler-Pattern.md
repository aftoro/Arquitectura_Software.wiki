<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Migración a Microservicios (Strangler Pattern)</h1>
<h2>Matriz de Decisión</h2>

Módulo | Frecuencia de Cambio | Consumo de Recursos | Acoplamiento con BD | Decisión
-- | -- | -- | -- | --
Autenticación (registro/login) | Baja | Bajo | Alto | ✅ Mantener en Django
Gestión de Citas | Media | Medio | Muy Alto | ✅ Mantener en Django
Catálogo (barberos/servicios) | Baja | Bajo | Alto | ✅ Mantener en Django
Cotización de Citas | Alta | Bajo | Ninguno | 🔴 Estrangular → Flask


<p><strong>¿Por qué Cotización?</strong> Es lógica pura (multiplica precio por tipo de servicio), no consulta la base de datos, y es la que más puede cambiar con el tiempo (descuentos, tarifas, membresías). Si falla, no afecta el resto del sistema.</p>
<hr>
<h2>Separación Técnica</h2>
<h3>1. Microservicio Flask</h3>
<p>Recibe <code>precio_base</code> y <code>tipo</code> (normal / premium / vip) y devuelve el total calculado:</p>
<pre><code>POST /api/v2/funcionalidad
{ "precio_base": 50000, "tipo": "premium" }

→ { "total": 67500.0, "tipo": "premium", "precio_base": 50000.0 }
</code></pre>
<h3>2. Enrutamiento con Nginx</h3>
<pre><code class="language-nginx"># Tráfico legacy → Django
location /api/v1/ {
    proxy_pass http://django:8000/api/v1/;
}

# Módulo estrangulado → Flask
location = /api/v2/funcionalidad {
    proxy_pass http://flask_service:5000/api/v2/funcionalidad;
}
</code></pre>
<h3>3. Arquitectura resultante</h3>
<pre><code>Cliente
   └── Nginx :8080
         ├── /api/v1/*              → Django :8000  (monolito)
         └── /api/v2/funcionalidad  → Flask :5000   (microservicio)
</code></pre>
<p>Los tres servicios (Django, Flask, Nginx) se levantan juntos con <code>docker compose up --build</code>.</p></body></html><!--EndFragment-->
</body>
</html>