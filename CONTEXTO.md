# Libreta de Novedades del Móvil — CONTEXTO (v2: QR + recorrido GPS)

Reemplaza la "Libreta de Novedades del Móvil" en papel. El personal la completa desde el celular; administración la recibe en un panel, ve el recorrido del móvil en el mapa y la imprime con el mismo formato (A4).

## Archivos
- `movil.html` — app del personal (Android / iPhone).
- `admin.html` — panel: libretas, mapa en vivo, personal, internos/QR e impresión.
- `supabase.sql` — tablas, seguridad (RLS) y funciones. Se puede volver a correr sobre la versión anterior.
- `stage.html` — solo para grabar el video demo (no se sube).

## Ingreso (QR + L.P. + PIN)
1. Cada interno tiene un QR propio (código secreto aleatorio). Se imprime desde Panel → Internos → "Imprimir QR" y se pega dentro del móvil.
2. El efectivo escanea el QR: con la cámara de la app ("Abrir cámara y escanear") o con la cámara del teléfono, que abre `movil.html?q=CÓDIGO`.
3. Recién ahí puede poner L.P. y PIN. El escaneo vale 10 minutos (`CONFIG.QR_VALIDEZ_MIN`).
4. El servidor valida el QR en cada envío. El interno de la libreta siempre es el del QR (no se puede tipear otro).
5. Al cerrar la libreta se cierra la sesión: el próximo servicio exige escanear de nuevo.
6. "Generar QR nuevo" invalida el anterior (si se pierde o se fotografía).

## Recorrido GPS
- Arranca solo al recibir el móvil. Guarda un punto cada 25 m o cada 60 s (`CONFIG.GPS_METROS` / `GPS_SEGUNDOS`), descarta lecturas con precisión peor a 150 m.
- Los puntos se guardan en el celular y se envían en tandas (sirve sin señal).
- Cada carga de combustible y observación guarda dónde se hizo.
- Mantiene la pantalla encendida (Wake Lock) mientras marca.
- **Límite de la versión web:** si el celular bloquea la pantalla o se cambia de app, el navegador pausa el GPS. Para seguimiento con pantalla apagada hay que compilarla como APK (Capacitor + plugin de geolocalización en segundo plano).
- Panel: en "Ver" de cada libreta → mapa con trazado, inicio/fin, cargas y novedades, km GPS vs km odómetro, velocidad máxima. Pestaña "Mapa en vivo": última posición de los móviles en servicio (actualiza cada 20 s).
- Mapas: Leaflet + OpenStreetMap (por CDN). Sin internet dibuja solo el trazado.

## Flujo de la libreta
Recibir móvil (horario, km, tanque, elementos SI/NO, novedad) → cargas de combustible → observaciones → finalizar (tarjeta 16 dígitos, km final, tanque, novedad, a quién entrega) → llega al panel con Nº de folio → imprimir.

## Puesta en marcha
1. Supabase → SQL Editor → pegar `supabase.sql` → Run.
2. Authentication → Users → Add user (admin). Desactivar "Allow new users to sign up".
3. `insert into public.admins(email) values ('email-del-admin');`
4. En `movil.html` y `admin.html` completar `SUPABASE_URL` y `SUPABASE_ANON_KEY`. En `admin.html`, `APP_URL` = dirección pública de movil.html (si está vacío usa la misma carpeta del panel).
5. Subir a GitHub Pages (HTTPS obligatorio para cámara y GPS).
6. Panel: cargar internos → imprimir y pegar los QR → cargar personal con PIN.

## Modo demo
Con `SUPABASE_URL` vacío todo queda en el navegador. En la pantalla de escaneo aparecen botones para simular el QR de cada interno. Demo: L.P. 2373 · PIN 1234.

## Instalación actual (dic 2026)
- Supabase: organización "Libreta Movil", proyecto `libreta-movil` → https://dxegabfumpwvkraswbto.supabase.co (base ya cargada, registro libre desactivado, interno 1485 cargado).
- GitHub: repositorio `proyectodiaz-lang/libreta-movil` (público).
- Links una vez activado GitHub Pages:
  - App del personal: https://proyectodiaz-lang.github.io/libreta-movil/movil.html
  - Panel: https://proyectodiaz-lang.github.io/libreta-movil/admin.html
- La clave anon y la URL van en `config.js` (compartido por las dos páginas).
