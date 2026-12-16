# cosmic-settings en COSMIC

Categoría: Núcleo del escritorio

## Rol en COSMIC
Aplicación de configuración: páginas de red, apariencia, paneles, pantallas, sonido, energía, aplicaciones, etc.

## Relación con otros componentes
Habla con cosmic-settings-daemon para aplicar cambios y usa libcosmic para la UI. Tiene `TESTING.md` con checklist de regresión.

## Build, check y pruebas
```bash
just build-release
just check
```

Puntos de entrada útiles: Crates/páginas en el workspace; `TESTING.md` lista qué probar según el área.

Dificultad orientativa: ★★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-settings` · Upstream: `pop-os/cosmic-settings`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`
