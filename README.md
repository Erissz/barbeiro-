
# Matheus Barber Stylus — App (Next.js + Tailwind)

Tema **preto/amarelo/branco**, **menu lateral**, telas de **Barbeiros** (com **remover/editar**), **Serviços** (com **remover/editar**), **Novo atendimento** (comissão e **WhatsApp Web/Cloud API**), e **Relatórios** (placeholder).

## Como rodar
```bash
npm install
npm run dev
```
Acesse `http://localhost:3000`.

## WhatsApp Cloud API (opcional)
Crie `.env.local` na raiz:
```
GRAPH_VERSION=v24.0
WA_PHONE_NUMBER_ID=SEU_PHONE_NUMBER_ID
WA_ACCESS_TOKEN=SEU_ACCESS_TOKEN
```

## WhatsApp Web
No **Novo atendimento**, o botão **Enviar via WhatsApp Web** abre `https://wa.me/{numero}?text=...` com a mensagem pronta para confirmação manual no tablet.

## Alias de paths
`tsconfig.json` contém:
```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  }
}
```

## Observação
Armazenamento em memória para testes. Em produção, troque por SQLite/Postgres.
