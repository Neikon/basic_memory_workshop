# Workshop: memoria para agentes de IA

Mini-web estática para un workshop visual sobre gestión de memoria para agentes
de IA en desarrollo de software.

El contenido presenta una progresión práctica de madurez:

1. Sin memoria explícita.
2. Memoria en archivos como `AGENTS.md` o `MEMORY.md`.
3. Basic Memory MCP con notas atómicas, observaciones y relaciones.

El objetivo no es vender una herramienta, sino comparar pros, contras e impacto
en calidad de respuestas, velocidad de trabajo, continuidad, coste de contexto y
colaboración en equipos técnicos.

## Ver localmente

Puedes abrir `index.html` directamente en el navegador porque todos los recursos
usan rutas relativas.

También puedes servir la carpeta con un servidor estático:

```bash
python3 -m http.server 8000
```

Después abre:

```text
http://localhost:8000/
```

## Publicar con GitHub Pages

1. Sube estos archivos al repositorio.
2. En GitHub, ve a **Settings > Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Elige la rama que quieras publicar, normalmente `main`.
5. Selecciona la carpeta `/(root)`.
6. Guarda la configuración.

GitHub Pages publicará `index.html` como página principal. Las páginas
`etapa-1.html`, `etapa-2.html` y `etapa-3.html` quedan enlazadas con rutas
relativas compatibles con Pages.

## Estructura

```text
.
├── index.html
├── etapa-1.html
├── etapa-2.html
├── etapa-3.html
├── styles.css
└── README.md
```

## Datos usados

- Archivo monolítico: 2.523 tokens estimados.
- Basic Memory mínimo: 399 tokens estimados.
- Basic Memory con overview: 913 tokens estimados.
- Memoria disponible en Basic Memory: 9.985 tokens estimados.
- Ahorro inicial mínimo: 84%.
- Ahorro aproximado por intercambio con contexto mínimo: 2.124 tokens.
- Ahorro aproximado por intercambio con overview: 1.610 tokens.
- Ahorro aproximado en 10 intercambios con contexto mínimo: 21.240 tokens.
- Estimación usada: 4 caracteres por token.

"Menos tokens al empezar" se refiere a abrir una nueva sesión de trabajo o
reconstruir contexto inicial. En una conversación larga, el ahorro se mantiene
por turno si el proveedor reenvía el historial completo, porque la memoria
monolítica ya no viaja en cada intercambio. El coste económico final puede
variar si existe prompt caching, pero la ventaja de contexto sigue siendo real.
