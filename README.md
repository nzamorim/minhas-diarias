# Minhas Diárias

Aplicativo web progressivo (PWA) para controle de diárias, agendamentos de eventos e ganhos mensais/anuais. Funciona offline depois de instalado, com os dados salvos localmente no próprio aparelho.

Feito por [@nazaeventos](https://instagram.com/nazaeventos).

---

## ✨ Funcionalidades

- **Calendário visual** com estados por dia: livre (verde), a confirmar (amarelo), confirmado (vermelho) e ocupado (sublinhado).
- **Lançamento de diárias** com cliente/evento, horário de entrada/saída, valor, carga horária e cálculo automático de horas extras.
- **Dias consecutivos** (até 60 de uma vez) e **Duplicar +1** para criar rapidamente outra diária (mesmo dia, dia seguinte ou outra data), sem vínculo com a original.
- **Controle de pagamento** (Pago / A receber) e **confirmação** de agendamento.
- **Filtros** por cliente, por mês ou ano todo, e atalho "Hoje".
- **Balanço** em três visões: por mês, por cliente (anual) e por cliente/mês.
- **Recibo individual ou agrupado** (diárias "A receber" do cliente filtrado), com envio em **texto para WhatsApp** ou **PDF**.
- **Backup** em JSON (para trocar de celular ou não perder dados) e exportação em CSV para planilha.
- **PWA instalável** em Android e iPhone, com funcionamento offline via service worker.
- **Tema claro/escuro** automático e botão para ocultar valores em locais públicos.

---

## 📱 Como instalar

1. Acesse o app pelo navegador (link do GitHub Pages).
2. **Android (Chrome):** toque em "Instalar app" ou no menu → "Instalar aplicativo".
3. **iPhone (Safari):** toque em Compartilhar → "Adicionar à Tela de Início".

Depois de instalado, o app funciona sem internet. Os dados ficam salvos **somente no aparelho**.

---

## 🛠️ Tecnologias

- HTML5, CSS3 (variáveis, grid, flexbox, `prefers-color-scheme`)
- JavaScript puro (sem frameworks)
- `localStorage` para persistência local
- PWA: `manifest.json` + Service Worker (`sw.js`) para cache offline
- Impressão nativa (`window.print()`) para gerar PDF sem bibliotecas externas
- `navigator.clipboard` para copiar o resumo em texto

---

## ⚠️ Observações

- Os dados ficam salvos apenas no navegador/aparelho do usuário. Limpar os dados do navegador ou trocar de celular sem exportar o backup JSON resulta em perda dos dados.
- No iPhone, os dados do app instalado (Tela de Início) ficam separados dos dados do Safari.
- O app não envia dados para nenhum servidor: não há cadastro, login nem rastreamento.

---

## 📂 Estrutura

minhas-diarias/
├── index.html # aplicativo completo (HTML + CSS + JS)
├── manifest.json # configuração do PWA
├── sw.js # service worker (cache offline)
└── README.md # este arquivo


---

## 📄 Licença

Uso pessoal e educacional. Para outros usos, entre em contato pelo Instagram 
[@nazaeventos](https://instagram.com/nazaeventos).