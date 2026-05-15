# Plataforma Cheff

Base inicial da Plataforma Cheff consumindo um design system local.

## Estrutura

```txt
apps/web                  Aplicacao React/Vite
packages/design-system   Pacote local de componentes e tokens
```

## Como rodar

```bash
npm install
npm run dev
```

## Como evoluir para o design system real

Quando tiver acesso ao repositório original do Storybook:

1. Copie ou mova os componentes reais para `packages/design-system/src`.
2. Preserve os exports públicos em `packages/design-system/src/index.tsx`.
3. Mova tokens globais para `packages/design-system/src/styles.css`.
4. Substitua os componentes provisórios do app pelos componentes reais aos poucos.

Se o design system já existir como pacote npm privado, troque a dependência local em `apps/web/package.json`:

```json
"@plataforma-cheff/design-system": "file:../../packages/design-system"
```

por algo como:

```json
"@sua-empresa/design-system": "^1.0.0"
```
