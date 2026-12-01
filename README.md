# 👗 Personal Stylist Digital — Agente de Curadoria Contextual

Projeto prático desenvolvido durante o **Bootcamp Bradesco – Agentes de IA do Zero à Prática (DIO)**, unindo visão de negócio no varejo de moda, experiência do cliente (CX) e Inteligência Artificial aplicada.

---

## 🎯 Problema de Negócio
No e-commerce de moda, chatbots tradicionais baseados em menus rígidos não conseguem lidar com variáveis subjetivas de compra — como modelagem, caimento, ocasião e clima. Isso gera abandono de carrinho e altas taxas de devolução por erro de tamanho ou expectativa.

## 💡 A Solução
Um **Agente de IA** que atua como consultor de estilo digital:
- **Entende o contexto:** Interpreta ocasião, clima e preferência estética do cliente.
- **Consulta dados reais:** Filtra apenas peças disponíveis no catálogo (`catalogo.json`), evitando recomendações de produtos esgotados ou inexistentes (prevenção de alucinação).
- **Respeita regras de moda:** Aplica critérios técnicos de tecido (ex.: priorizar linho e viscose no calor) e etiqueta (ex.: evitar branco/off-white para convidadas em casamentos).

---

## 📂 Estrutura do Repositório
- `README.md`: Documentação e visão de produto do projeto.
- `catalogo.json`: Base estruturada de produtos com atributos de moda (tecido, paleta, ocasião e grade de tamanhos).
- `system_prompt.md`: Instruções de sistema, regras de negócio e formato de resposta do agente.

---

## 💬 Exemplo de Uso

**Entrada do cliente:**
> *"Preciso de um look elegante para um casamento de dia no campo. Uso tamanho M."*

**Raciocínio e Saída esperada do Agente:**
- **Leitura do Contexto:** Evento formal diurno ao ar livre (clima ameno/quente), exigindo tecidos respiráveis e respeito à etiqueta de casamento.
- **Sugestão de Look:** **Vestido Midi Fluido Floral** (`MOD-001`) em viscose leve na cor Verde Sálvia — ideal para o clima do campo e alinhado à paleta natural. *(Nota: O Conjunto Alfaiataria Linho Off-White foi descartado pela regra de etiqueta para convidadas).*
- **Disponibilidade:** Tamanho **M** disponível em estoque (R$ 289,90).

---

## 🚀 Próximos Passos (Evolução no Bootcamp)
- [ ] Migrar o catálogo JSON para um banco de dados relacional em **SQL**.
- [ ] Implementar fluxo multiagente em **Python + CrewAI** (separando o *Consultor de Estilo* do *Auditor de Estoque*).
- [ ] Criar interface visual interativa no **Lovable**.

---

👩‍💻 **Autora:** Jaqueline Alves Carneiro — [LinkedIn](https://www.linkedin.com/in/jaqueline-alves-carneiro)
