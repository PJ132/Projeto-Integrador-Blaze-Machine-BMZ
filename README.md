# Projeto-Integrador-Blaze-Machine-BMZ

# Projeto Integrador — Competição de Carrinhos

## Equipe

**Nome da equipe: Blaze Machine (Sigla: BMZ)**
**Turma: Mecatrônica 3º ano vespertino (Integrado)** 
**Professor técnico: Gustavo Lima**

### Integrantes e áreas de atuação

| Integrante | Área principal | Responsabilidades |
|---|---|---|
| Elias Da Silva Araújo Correia | Piloto e calibração | Testes de dirigibilidade, calibração e operação |
| Geovana Natália Albuquerque De Lima | Mecânica | Chassi, direção, transmissão e montagem |
| Rúbia Evellyn Alves Da Silva | Projeto e documentação | Arquitetura, desenhos, organização da documentação |
| João Pedro De Lima Félix | Eletrônica e integração elétrica | Alimentação, drivers, motores, sensores e conexões |
| Jair Alberti Da Silva Filho | Software e controle | Comunicação, controle, sensores e automação |

> As áreas acima indicam a responsabilidade principal de cada integrante, mas o trabalho pode ser compartilhado entre a equipe.

---

## 1. Objetivo do projeto

Desenvolver um veículo terrestre em pequena escala para participação na Competição de Carrinhos do Projeto Integrador. O veículo deverá percorrer a pista definida pela organização, respeitando os requisitos do regulamento e utilizando a interface de controle disponibilizada.

---

## 2. Conceito da solução

- arquitetura de tração: Dois Motores DC;
- direção: Tração direcional;
- controlador principal: ESP32 C3 SuperMini;
- driver de motores: L298N;
- câmera embarcada: Telefone;
- estratégia de alimentação: Bateria;

---

## 3. Arquitetura geral

link da arquitetura
[docs/arquitetura/](https://github.com/PJ132/Projeto-Integrador-Blaze-Machine-BMZ/blob/83631643438e5341fca1f83ca0dd03557453b00f/docs/Arquitetura%20Geral%20BMZ.drawio%20(8).png)

### Subsistemas

- **Mecânica:** o nosso carrinho é composto por um chassi de duas rodas motrizes, um suporte para bateria com chave on/off, dois motores DC e uma roda boba para auxiliar no equilíbrio.
- **Eletrônica:** Composto pelo ESP32 C3 SuperMini, responsável pelo controle principal do sistema, pelo driver de motores L298N, que realiza o acionamento dos dois motores DC, além dos cabos jumpers e um mini protoboard.
- **Software:** Desenvolvido em C++ e feito pelo programa "Arduino IDE", responsável pelo processamento dos comandos recebidos, controle da movimentação do carrinho e gerenciamento dos motores por meio do ESP32 C3 SuperMini.
- **Comunicação:** Realizada por meio de uma conexão Wi-Fi, utilizando o protocolo MQTT para transmitir os comandos de controle entre o sistema e o carrinho. Além disso, utiliza um celular com o aplicativo IP Webcam para realizar a transmissão de vídeo.
- **Alimentação:** Realizada por meio de uma bateria de lítio 18650 com 12V, responsável por fornecer energia aos componentes eletrônicos e aos motores do carrinho.

---

## 4. Estado atual do desenvolvimento

Atualizar esta seção ao longo do projeto.

### Concluído

- [X] Definição da arquitetura geral
- [X] Projeto mecânico inicial
- [X] Diagrama elétrico inicial
- [X] Comunicação com o sistema da organização
- [X] Controle dos motores em bancada
- [X] Integração mecânica
- [X] Integração eletroeletrônica
- [X] Teste do veículo em movimento
- [X] Integração da câmera
- [ ] Outros: ____________________

### Em desenvolvimento

Descrever as atividades em andamento.

### Pendências principais

Descrever os principais pontos ainda não resolvidos.

---

## 5. Planejamento

O planejamento semanal da equipe está disponível em:

[`PLANEJAMENTO`](PLANEJAMENTO.md)

O registro semanal de atividades está disponível em:

[`PROGRESSO`](PROGRESSO.md)

---

## 6. Documentação técnica

Organização da documentação técnica, nas seguintes pastas:

```text
docs/
├── Registro de testes
```

### Documentos disponíveis

[`Registro de testes`](https://github.com/PJ132/Projeto-Integrador-Blaze-Machine-BMZ/blob/main/docs/testes/Registros%20de%20testes.md)

---

## 7. Materiais e componentes

| Item | Quantidade | Origem | Situação |
|---|---:|---|---|
| ESP32 | 1 | Kit da organização | Disponível |
| Cabo USB pra esp32 | 1 | Kit da organização | Disponível |
| Motor DC | 2 | Kit da organização | Disponível |
| Suportes de Motor | 4 |Kit da organização | Disponível |
| Driver de motor: L298N | 1 | Kit da organização | Disponível |
| Roda boba | 1 | Kit da organização | Disponível |
| Base de acrílico | 1 |Kit da organização | Disponível |
| Parafusos | 4 | Kit da organização | Disponível |
| Porcas | 4 | Kit da organização | Disponível |

---

## 8. Comunicação com a organização

### Comandos

- Protocolo: UDP unicast
- Porta: 5000
- Formato: JSON em UTF-8
- Frequência nominal: 60 Hz

Formato esperado:

```json
{
  "sequencia": 123,
  "volante": 0,
  "aceleracao": 0,
  "habilitado": true
}
```

### Telemetria

- Protocolo: MQTT 3.1.1 sobre TCP
- Porta: 1883
- Tópico previsto: `carrinhos/<equipe>/telemetria`

Os campos definitivos de telemetria serão definidos pela equipe em conjunto com os professores.

---

## 9. Testes realizados

[`Registro dos testes`](https://github.com/PJ132/Projeto-Integrador-Blaze-Machine-BMZ/blob/main/docs/testes/Registros%20de%20testes.md)

---

## 10. Observações

Registrar aqui informações importantes que não se encaixem nas demais seções.
