# Projeto de Data Center Tier II - Indústria de Games | Região Amazônica

## 📌 Sobre o Projeto
Este projeto apresenta a concepção técnica de uma infraestrutura de Data Center Tier II dedicada ao suporte das operações de uma empresa da indústria de games, localizada na Região Amazônica. O planejamento abrange desde a engenharia civil e elétrica até a climatização, segurança física, cibersegurança e gestão operacional.

## ⚙️ Especificações Técnicas
- **Classificação:** Tier II Uptime Institute / ANSI/TIA-942-B
- **Capacidade:** 100 kW de carga de TI instalada (20-25 racks)
- **Disponibilidade:** 99,741% (≤ 22 horas de downtime/ano)
- **Redundância:** N+1 em todos os subsistemas críticos

## 🛡️ Topologia de Rede e Cibersegurança
A arquitetura lógica foi desenhada com foco em alta disponibilidade e mitigação de ataques (cenário crítico na indústria de games):
- **Topologia Física:** Top-of-Rack (ToR) com backbone em fibra óptica multimodo (OM4).
- **Segurança de Perímetro:** Next-Generation Firewalls (NGFW) em alta disponibilidade e Sistemas de Detecção e Prevenção de Intrusões (IDS/IPS).
- **Proteção e Gerenciamento:** Mitigação Anti-DDoS na camada de borda e rede de gerência Out-of-Band Management (OOBM) isolada por VLANs.
- **Normas Aplicadas:** NBR ISO/IEC 27001:2022 e framework NIST.

## ⚡ Energia e Climatização
- **Topologia Elétrica:** Redundância N+1 com UPS de dupla conversão (IEC 62040-3) e Grupo Gerador a diesel com autonomia de 48h.
- **Controle Térmico:** Arranjo de corredores quentes e frios (Hot Aisle / Cold Aisle) com unidades CRAC Inverter (N+1), buscando um PUE-alvo entre 1,5 e 1,6.

## 🔒 Segurança Física e Prevenção
- **Controle de Acesso:** Arquitetura em camadas com biometria, cartões RFID MIFARE DESFire EV3 e CFTV com análise de vídeo por Inteligência Artificial.
- **Combate a Incêndio:** Sistema de detecção precoce por aspiração contínua (VESDA) e supressão por gás limpo (Novec 1230 ou FM-200).
- **Proteção Ambiental:** Impermeabilização dupla contra alagamentos e SPDA dimensionado para o nível máximo (NPT I da NBR 5419:2015).

## 👥 Equipe do Projeto
- **Jackeline Pereira Domingues:** Coordenação e Organização
- **Henrique Aufusto da Silva Jeremias:** Infraestrutura Civil e Redes
- **Marcos Derick Correa Santa Brigida:** Energia e O&M
- **Yuri Afonso Costa da Silva:** Segurança Física e Lógica
- **Igor Alexsandro Barbosa da Costa:** Cronograma e Apresentação
