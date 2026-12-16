# 🚚 NewGen Logistics — Monitoramento Veicular Urbano via LoRa

> ⚠️ **Status do Projeto:** Em fase de **desenvolvimento e pesquisa**. O vídeo de demonstração apresenta apenas uma **simulação** do conceito e da interface/arquitetura.

Solução de rastreamento, telemetria e comunicação para veículos de transporte na **malha urbana** utilizando **LoRa**, projetada para operar **sem dependência de conexão à internet** e com **baixo consumo energético**.

---

## 🎥 Simulação do Sistema

> *Simulação conceitual monitoramento de veículos urbanos, visualização de carga/veículos e métricas da interface LoRa.*

https://github.com/user-attachments/assets/3021c501-0974-44ef-b251-dec0a117c2fb

## 📷 Imagens e Arquitetura Conceitual

### Rastreamento e Telemetria em Transporte de Carga
Ilustração de telemetria veicular e acompanhamento de rota/posição aplicado a operações logísticas:

<p align="center">
  <img width="75%" alt="Simulação de rastreamento" src="https://github.com/user-attachments/assets/298e7abc-c108-488c-bd8f-83a7bb8158a8" />
</p>

### Topologia de Rede / Encaminhamento via LoRa
Diagrama ilustrativo de nós com **LoRa** encaminhando dados entre pontos/relés até um nó coletor (**SINK**):

<p align="center">
---<img width="65%" alt="Estrutura básica da rede meshtatic" src="https://github.com/user-attachments/assets/b72b6242-a5d3-48e7-aa0e-ddc67329cbfb" />
</p>

---

## ⚙️ Funcionalidades Planejadas / Conceituais

- **Operação Offline na Malha Urbana:** Troca de pacotes de telemetria e localização via rádio **LoRa** sem depender de redes celulares ou internet.
- **Baixo Consumo Energético:** Estratégias de transmissão periódica, pacotes compactos e modos de economia de energia para nodes embarcados.
- **Acompanhamento de Frota e Rota:** Visualização de veículos urbanos, status de conexão, eventos e métricas de enlace (como RSSI/SNR na simulação).
- **Visão de Carga e Operação (Simulação):** Conceitos de acompanhamento de carregamento, distribuição e alertas operacionais na interface.

---

## 🛠️ Tecnologias e Componentes em Pesquisa

- **Comunicação Sem Fio:** LoRa (sub-GHz, comunicação de longo alcance e baixo consumo)
- **Computação Embarcada / Prototipagem:** Microcontroladores (ex.: família ESP32 em testes/arquitetura)
- **Visualização e Simulação:** Painel/simulador de malha urbana, rotas e métricas de rede

---

## 📌 (Em Pesquisa e Desenvolvimento)
