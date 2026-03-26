# Reporte Técnico: Protocolo de Consenso SCP

## 1. Fundamentos del SCP

El **Stellar Consensus Protocol (SCP)** se basa en el modelo de *Federated Byzantine Agreement (FBA)* y se sustenta en cuatro pilares fundamentales:

- **Control Descentralizado**:  
  Cada nodo decide con qué otros nodos confiar, formando *quorum slices* que se federan para alcanzar consenso sin necesidad de una autoridad central.

- **Baja Latencia**:  
  SCP permite tiempos de confirmación de 3–5 segundos, lo que lo hace adecuado para aplicaciones financieras y pagos en tiempo real.

- **Confianza Flexible**:  
  Los nodos pueden elegir dinámicamente sus pares de confianza, lo que otorga adaptabilidad frente a cambios en la red.

- **Seguridad Asintótica**:  
  El protocolo garantiza que, mientras más nodos honestos participen, más difícil será para actores maliciosos comprometer el consenso.

Estos pilares interactúan para lograr un equilibrio entre eficiencia, seguridad y descentralización, diferenciando a SCP de otros mecanismos como PoW y PoS.

---

## 2. Análisis de Quorum Slices

Los **Quorum Slices** son subconjuntos de nodos que un participante considera suficientes para alcanzar consenso. Al federarse, estos slices forman el **quórum global**, asegurando que las decisiones no dependan de un único grupo centralizado.

- **Prevención de Centralización**:  
  Al distribuir la confianza entre múltiples slices, SCP evita que un solo actor concentre el poder de validación.

- **Proceso de Votación**:  
  Cada nodo vota dentro de su slice, y las decisiones se propagan hasta que se alcanza un acuerdo global.

- **Diferencia Operativa**:  
  Un *Quorum* es el conjunto global necesario para consenso, mientras que un *Quorum Slice* es la perspectiva local de cada nodo.

---

## 3. Comparativa Técnica con PoW y PoS

| Mecanismo           | Consumo Energético              | Velocidad de Confirmación | Finalidad (Finality)                                |
|--------------------|--------------------------------|---------------------------|----------------------------------------------------|
| SCP (Stellar)      | Muy bajo (no requiere minería) | 3–5 segundos              | Finalidad rápida y determinística                  |
| PoW (Bitcoin)      | Muy alto (≈ 120 TWh/año)       | 10–60 minutos             | Probabilística, múltiples confirmaciones           |
| PoS (Ethereum 2.0) | Bajo–medio                     | 12–15 segundos            | Más rápida que PoW, depende de validadores         |

**Conclusión técnica:**  
SCP supera a PoW y PoS en velocidad y eficiencia energética, aunque su seguridad depende de la correcta configuración de los quorum slices.

---

## 4. Limitaciones y Factibilidad

### Limitaciones reales

- Dependencia de nodos de confianza:  
  Si los quorum slices están mal configurados, puede haber riesgos de centralización.

- Menor adopción que PoW/PoS:  
  SCP es menos conocido en comparación con Bitcoin o Ethereum.

### Factibilidad

- SCP es ideal para **redes de pagos internacionales** y **sistemas financieros** que requieren baja latencia.

- Ejemplo:  
  Stellar se utiliza para transferencias transfronterizas rápidas y de bajo costo.

---

## 5. Conclusiones

El SCP ofrece una alternativa sólida frente a PoW y PoS, destacando por su rapidez y bajo consumo energético.  Su principal reto es la correcta configuración de los quorum slices para evitar riesgos de centralización.  En aplicaciones financieras y de pagos globales, SCP resulta una opción altamente factible.