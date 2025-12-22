# Coordinadora Microfrontends

Guía rápida para levantar todos los microfrontends desde este monorepo.

## Requisitos
- Node.js y npm instalados.

## Inicializar submódulos
Clona el repo y luego sincroniza los submódulos:

```bash
git submodule update --init --recursive
```

## Instalar dependencias y correr cada microfrontend
Para cada carpeta (`auth-mfe`, `container-mfe`, `order-mfe`, `quotation-mfe`, `tracking-mfe`):

```bash
cd <carpeta-mfe>
npm install
npm run dev
```

Ejemplo:

```bash
cd auth-mfe
npm install
npm run dev
```

Repite los mismos pasos en cada módulo indicado. Si necesitas correr varios a la vez, abre una terminal por módulo.
