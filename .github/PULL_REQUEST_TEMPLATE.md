## Qué cambia y por qué

<!-- Describe el problema y la solución en pocas líneas. Enlaza el issue: Closes #123 -->

## Lista de verificación

- [ ] `php php/tests/run.php` pasa
- [ ] `dotnet test dotnet/DteChile.sln` pasa
- [ ] Si cambia el comportamiento, trae pruebas en **PHP y en C#** (las dos implementaciones siguen en paridad)
- [ ] Si cambia un esquema oficial: reemplacé el XSD en `schemas/`, ejecuté `python3 tools/gen_spec.py` y confirmé `spec/`, `php/resources/spec` y `dotnet/src/DteChile/Resources/spec` juntos
- [ ] No incluyo certificados, CAF reales, claves, RUT ni datos de contribuyentes reales, ni PDFs del SII
- [ ] Actualicé el README o el CHANGELOG si cambia el comportamiento
- [ ] Acepto que mi aporte se publique bajo la licencia MIT del proyecto
