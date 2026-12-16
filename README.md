# 🚚 NewGen Logistics — Monitoramento Veicular Urbano via LoRa

> ⚠️ **Status do Projeto:** Em fase de **desenvolvimento e pesquisa**. O vídeo de demonstração apresenta apenas uma **simulação** do conceito e da interface/arquitetura proposta.

Solução de rastreamento, telemetria e comunicação para veículos de transporte na **malha urbana** utilizando **LoRa**, projetada para operar **sem dependência de conexão à internet** e com **baixo consumo energético**.

---

## 🎥 Simulação do Sistema

> *Simulação conceitual de monitoramento em malha urbana, visualização de carga/veículos e métricas de enlace LoRa.*

https://github.com/user-attachments/assets/cba424a5-687f-4929-a77b-b7d0dd43f79b

---

## 📷 Imagens e Arquitetura Conceitual

### Rastreamento e Telemetria em Transporte de Carga
Ilustração de telemetria veicular e acompanhamento de rota/posição aplicado a operações logísticas:

<p align="center">
  <img src="Udjw5ke.jpg" alt="Conceito de rastreamento e telemetria veicular em rota" width="75%" />
</p>

### Topologia de Rede / Encaminhamento via LoRa
Diagrama ilustrativo de nós com **ESP32 + LoRa** encaminhando dados entre pontos/relés até um nó coletor (**SINK**):

<p align="center">
  <img src="61129937-74f4ab80-a4ad-11e9-88e8-814fa2e26bc2.png" alt="Topologia de rede LoRa com nós ESP32 até o SINK" width="65%" />
</p>

---

## ⚙️ Funcionalidades Planejadas / Conceituais

- **Operação Offline na Malha Urbana:** Troca de pacotes de telemetria e localização via rádio **LoRa** sem depender de redes celulares ou internet contínua.
- **Baixo Consumo Energético:** Estratégias de transmissão periódica, pacotes compactos e modos de economia de energia para nodes embarcados.
- **Acompanhamento de Frota e Rota:** Visualização de veículos em malha urbana, status de conexão, eventos e métricas de enlace (como RSSI/SNR na simulação).
- **Visão de Carga e Operação (Simulação):** Conceitos de acompanhamento de carregamento, distribuição e alertas operacionais na interface simulada.

---

## 🛠️ Tecnologias e Componentes em Pesquisa

- **Comunicação Sem Fio:** LoRa (sub-GHz, comunicação de longo alcance e baixo consumo)
- **Computação Embarcada / Prototipagem:** Microcontroladores (ex.: família ESP32 em testes/arquitetura)
- **Visualização e Simulação:** Painel/simulador de malha urbana, rotas e métricas de rede

---

## 📌 Próximos Passos (Pesquisa e Desenvolvimento)

- Validar alcance, latência e perda de pacotes em cenários urbanos reais com obstáculos.
- Otimizar o protocolo de pacotes e ciclos de trabalho (*duty cycle* / *sleep*) para reduzir consumo.
- Integrar hardware físico de campo com os coletores/gateways da rede.
