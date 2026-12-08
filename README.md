# Áquila Pro v2.2.0 — IA Educacional Soberana

Site institucional oficial publicado em: https://andrejrunb.github.io/

## Visão Geral
O **Áquila Pro v2.2.0** é um ecossistema escolar **Edge-First** e **Offline-First** projetado para funcionar na infraestrutura já existente da escola, sem dependência de internet contínua e sem exposição de dados reais de estudantes em nuvens externas.

### Pilares Arquiteturais
- **6 Portais Integrados em Ciclo Fechado:** Secretaria Digital, Coordenação Pedagógica, Portal do Professor, Pais & Família, Portal do Aluno e Direção Executiva.
- **Núcleo Local Soberano (`Edge`):** Banco local `SQLite` em modo `WAL` com tempo de resposta medido em **6,4 ms**, snapshots atômicos cifrados (`AES-256-GCM` + `SHA-256`) em `< 500 ms` e WebSocket LAN autenticado por **HMAC-SHA256**.
- **Conformidade Nativa à Resolução CNE/CP nº 1/2026:** Todo conteúdo didático ou avaliativo gerado por IA carrega o selo obrigatório *“Rascunho IA — Aguardando Validação Docente”*, somado à correção OMR *Human-in-the-Loop* (limiar `Δfill < 25%` direcionado para arbitragem docente em 1 clique).
- **Proteção de Menores (`LGPD Art. 14`, `ECA Digital` e `Enunciado CD/ANPD nº 01/2023`):** Implantação em campo com **zero coleta biométrica** nos pilotos escolares e zero envio de PII real de estudantes para APIs externas.
- **Orquestração Multiagente com Revisão Contrastiva em 2 Estágios:** Gate determinístico local (`0` tokens) combinado a auditoria por modelo revisor independente antes da revisão humana docente.

## Contato Institucional
- **Liderança / Proponente:** André Ricardo Pinheiro da Silva Junior
- **Base Operacional:** Formosa — Goiás, Brasil
- **E-mail:** andrejrciencias@gmail.com
- **Site Oficial:** https://andrejrunb.github.io/
