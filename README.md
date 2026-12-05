# FNT Labs

Site da FNT Labs: estúdio de sites e sistemas (sites institucionais, sistema de estoque e painel do dono, agenda online, cardápio digital, lojas virtuais e automações).

Site estático em um único arquivo (`index.html`), sem build. Publicado na Vercel.

## Onde editar
No final do `index.html`, no bloco `CONFIGURAÇÃO`:
- `WA_LUIS` / `WA_JON`: números de WhatsApp dos sócios
- `COURSE_URL`: link do curso na Kiwify (aparece só no rodapé)
- `PROMO_END` / `PROMO_OFF`: fim e percentual da promoção. Depois da data, os preços voltam sozinhos ao valor cheio e a faixa da Black Friday some.

Preços dos pacotes: atributos `data-p`, `data-old` e `data-save` nos cards da seção `#pacotes`.
