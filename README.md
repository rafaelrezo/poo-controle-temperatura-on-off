# Atividade: Controle de Temperatura com Ventilador (On/Off)

## Contexto (história rápida)
Você está ajudando a automatizar a ventilação de um pequeno gabinete industrial que abriga componentes eletrônicos.  
Há:
- um **sensor de temperatura** que mede a temperatura interna (com possibilidade de pequeno erro de calibração),
- um **ventilador (atuador)** que resfria quando está ligado,
- e um **controlador on/off** com histerese: liga o ventilador quando está quente demais e desliga quando esfria o suficiente.

A cada “segundo” de simulação, o gabinete tende a aquecer um pouco por causa dos equipamentos internos; se o ventilador estiver ligado, ele reduz a temperatura.

---

## Objetivos de aprendizagem
- **Classes e objetos**: modelar sensor, ventilador e controlador como entidades.
- **Encapsulamento**: manter estados internos privados; expor uma interface segura.
- **Construtores** (incluindo **overload**): oferecer inicializações úteis e com validação.
- **Especificadores de acesso**: `private` para estado, `public` para interface.
- **Reutilização e coesão**: separar responsabilidades (medir vs. decidir vs. atuar).

---

## O que você precisa entregar
1. As classes **`TemperatureSensor`**, **`Fan`** e **`OnOffController`** implementadas conforme a especificação abaixo.
2. O programa deve **compilar e rodar** usando a `main` fornecida.
3. A saída deve mostrar, a cada segundo, a temperatura lida e se o ventilador está **ON/OFF**.

> 💡 **Dica:** Leia a `main` e **liste quais métodos** ela chama. Isso te dirá **o nome**, **os parâmetros** e **o tipo de retorno** que você precisa implementar. 😉

---

## Especificação das classes

### 1) `TemperatureSensor`
Representa um sensor que reporta a temperatura do gabinete.

**Atributos (privados):**
- `double tempC_` — temperatura “real” do ambiente (estado interno da simulação).
- `double offset_` — desvio de calibração (pode ser positivo ou negativo).

**Construtores:**
- `TemperatureSensor(double startC, double offset = 0.0)`
- **Overload** sem argumentos: inicia em 25.0 °C e offset 0.0.

**Métodos (públicos):**
- `double readC() const`  
  Retorna a **leitura** do sensor: `tempC_ + offset_`.
- `void setOffset(double off)`  
  Ajusta o offset. (Boa prática: validar um intervalo razoável, ex.: -2.0 a +2.0.)
- `double offset() const`  
  Retorna o offset atual.
- `void drift(double delta)`  
  Aplica uma variação à temperatura real (simula aquecimento/resfriamento do ambiente).
- `void clamp(double minC, double maxC)`  
  Mantém `tempC_` dentro dos limites (ex.: 0 a 60 °C).

---

### 2) `Fan`
Atuador que resfria quando ligado.

**Atributos (privados):**
- `bool on_` — estado atual (ligado/desligado).
- `double coolingRateCps_` — quanto **reduz** a temperatura por segundo **quando ligado** (°C/s).

**Construtores:**
- `Fan(double coolingRateCps)` — **validar**: deve ser > 0.
- **Overload** sem argumentos: usar valor padrão (ex.: 0.3 °C/s).

**Métodos (públicos):**
- `void turnOn()`, `void turnOff()`, `bool isOn() const`
- `double coolingEffect() const`  
  Retorna `-coolingRateCps_` se ligado; senão `0.0`.

---

### 3) `OnOffController`
Decide ligar/desligar o ventilador a partir da leitura do sensor, com **histerese**.

**Atributos (privados):**
- `double minC_` — **desliga** o ventilador quando leitura **< minC_**.
- `double maxC_` — **liga** o ventilador quando leitura **> maxC_**.

**Construtores:**
- `OnOffController(double minC, double maxC)` — **validar**: `minC < maxC`.
- **Overload** sem argumentos: histerese padrão **24.0–26.0 °C**.

**Métodos (públicos):**
- `void control(const TemperatureSensor& sensor, Fan& fan) const`  
  - Se `sensor.readC() > maxC_` → `fan.turnOn()`
  - Se `sensor.readC() < minC_` → `fan.turnOff()`
  - Dentro da faixa `[minC_, maxC_]` mantém o estado (não altera o `fan`).

---

## Código fornecido ao aluno (apenas a `main`)
> Salve como `main.cpp`. **Você deve criar e implementar as três classes acima** no mesmo arquivo (acima da `main`) ou separar em `.hpp/.cpp` se preferir.

```cpp
#include <iostream>
#include <iomanip>
#include <stdexcept>

// TODO: implemente aqui as classes TemperatureSensor, Fan e OnOffController
// seguindo a especificação do enunciado.

// ---------------- Simulação ----------------
int main() {
    try {
        // Configuração inicial da simulação
        TemperatureSensor sensor(27.0, 0.0); // começa levemente quente
        Fan fan(0.4);                        // resfriamento de 0.4 °C/s quando ON
        OnOffController ctrl(24.0, 26.0);    // histerese: desliga <24, liga >26

        std::cout << std::fixed << std::setprecision(2);

        // Simula 30 "segundos"
        for (int t = 0; t < 30; ++t) {
            // Tendência natural do gabinete: aquece +0.10 °C/s
            sensor.drift(+0.10);

            // Controlador decide ligar/desligar baseado na LEITURA (com offset)
            ctrl.control(sensor, fan);

            // Se o ventilador estiver ligado, ele resfria
            sensor.drift(fan.coolingEffect());

            // Mantém dentro de limites físicos
            sensor.clamp(0.0, 60.0);

            std::cout << "t=" << t << "s"
                      << " | T=" << sensor.readC() << " °C"
                      << " | Fan=" << (fan.isOn() ? "ON" : "OFF")
                      << "\n";
        }
    } catch (const std::exception& e) {
        std::cerr << "Erro: " << e.what() << "\n";
        return 1;
    }
    return 0;
}
```
## Passo a passo sugerido

1. Leia o enunciado e sublinhe os nomes de classes e métodos.

2. Implemente TemperatureSensor primeiro (é a base das leituras).

3. Implemente Fan (estado on/off e efeito de resfriamento).

4. Implemente OnOffController (lógica de histerese).

5. Compile com frequência (erros de assinatura aparecem cedo).

6. Rode e observe: a temperatura deve oscilar na faixa, com o ventilador ligando/desligando.

7. (Opcional) ajuste parâmetros (offset, taxas, limites) e observe o impacto.


## Como compilar no Bash (Ubuntu/Linux ou WSL)
```bash
g++ -std=c++17 main.cpp -o controle && ./controle
```

## Exemplo de saída do programa

```text
t=0s | T=27.10 °C | Fan=ON
t=1s | T=26.80 °C | Fan=ON
t=2s | T=26.60 °C | Fan=ON
t=3s | T=26.40 °C | Fan=ON
t=4s | T=26.20 °C | Fan=ON
t=5s | T=26.00 °C | Fan=OFF
t=6s | T=26.10 °C | Fan=OFF
t=7s | T=26.20 °C | Fan=OFF
t=8s | T=26.30 °C | Fan=OFF
t=9s | T=26.40 °C | Fan=OFF
t=10s | T=26.50 °C | Fan=OFF
t=11s | T=26.60 °C | Fan=ON
t=12s | T=26.40 °C | Fan=ON
...
t=20s | T=26.00 °C | Fan=OFF
t=21s | T=26.10 °C | Fan=OFF
```