# Diagrama Institucional — SIDE y Comunidad de Inteligencia (1973-1983)

Diagrama de las instituciones detectadas en los documentos desclasificados y sus relaciones orgánicas, funcionales y de coordinación.

---

## 1. Organigrama general de la SIDE

```mermaid
graph TD
    PEN["🏛️ Presidencia de la Nación"]

    PEN --> SIDE["<b>SIDE</b><br/>Secretaría de Inteligencia de Estado<br/><i>Código: 5</i>"]
    PEN --> CNI["<b>CNI</b><br/>Central Nacional de Inteligencia<br/><i>Código: 4</i>"]

    SIDE --> AYU["Ayudantía General<br/><i>54</i>"]
    SIDE --> PLAN["Dir. Planeamiento<br/><i>51</i>"]
    SIDE --> ENI["Dir. Escuela Nacional<br/>de Inteligencia<br/><i>53</i>"]
    SIDE --> ALET["Dpto. Asesoría Letrada<br/><i>55</i>"]
    SIDE --> FIN["Dpto. Finanzas<br/><i>56</i>"]
    SIDE --> SCD["Div. Sistema de<br/>Computación de Datos<br/><i>52</i>"]
    SIDE --> DCS["Dir. Comunicación Social"]

    SIDE --> SUBA["<b>Subsecretaría A</b><br/>Inteligencia Interior<br/><i>Código: 8</i>"]
    SIDE --> SUBB["<b>Subsecretaría B</b><br/>Inteligencia Exterior<br/><i>Código: 3</i>"]
    SIDE --> SUBC["<b>Subsecretaría C</b><br/>Apoyo Logístico<br/><i>Código: 9</i>"]

    style PEN fill:#1a1a2e,color:#fff,stroke:#e94560
    style SIDE fill:#0f3460,color:#fff,stroke:#e94560,stroke-width:3px
    style CNI fill:#0f3460,color:#fff,stroke:#e94560,stroke-width:3px
    style SUBA fill:#16213e,color:#fff,stroke:#0ea5e9
    style SUBB fill:#16213e,color:#fff,stroke:#0ea5e9
    style SUBC fill:#16213e,color:#fff,stroke:#0ea5e9
    style DCS fill:#16213e,color:#fff,stroke:#f59e0b
    style ENI fill:#1e293b,color:#fff
    style PLAN fill:#1e293b,color:#fff
    style AYU fill:#1e293b,color:#fff
    style ALET fill:#1e293b,color:#fff
    style FIN fill:#1e293b,color:#fff
    style SCD fill:#1e293b,color:#fff
```

---

## 2. Subsecretaría "A" — Inteligencia Interior

```mermaid
graph TD
    SUBA["<b>Subsecretaría A</b><br/>Inteligencia Interior<br/><i>Código: 8</i>"]

    SUBA --> SGA["Secretaría General<br/><i>81</i>"]

    SUBA --> DII["<b>Dir. Inteligencia Interior</b><br/><i>82</i>"]
    DII --> SDII["Subdir. Inteligencia Interior<br/><i>821</i>"]
    DII --> CII["Central de Inteligencia<br/><i>822</i>"]
    CII --> SS["Sección Sala de Situación<br/><i>8221</i>"]
    CII --> SDIF["Sección Difusión<br/><i>8222</i>"]
    DII --> DPOL["Dpto. Político<br/><i>823</i>"]
    DPOL --> DAMB["Div. Ámbito Nacional<br/>y Provincial<br/><i>8231</i>"]
    DPOL --> DORG["Div. Organizaciones<br/>Políticas<br/><i>8232</i>"]
    DII --> DECO["Dpto. Económico<br/><i>824</i>"]
    DII --> DSUB["<b>Dpto. Subversión</b>"]
    DII --> DPSI["<b>Dpto. Psicológico</b>"]
    DII --> DCES["Dpto. Contraespionaje"]

    SUBA --> DRI["<b>Dir. Reunión Interior</b>"]
    DRI --> DDEL["Dpto. Delegaciones"]
    DDEL --> DELP["Delegaciones Provinciales<br/>Tipo A y B"]
    DDEL --> DELM["Delegaciones Ministeriales<br/>y Municipales"]
    DRI --> DOPE["Dpto. Operaciones"]
    DRI --> DCON["Dpto. Confidencial"]
    DRI --> DTEC["Dpto. Operaciones Técnicas"]

    SUBA --> DCI["<b>Dir. Contrainteligencia</b>"]
    DCI --> DMCI["Dpto. Medidas de<br/>Contrainteligencia"]

    SUBA --> DANT["<b>Dir. Antecedentes</b><br/><i>92</i>"]
    DANT --> DINF["Div. Informes"]
    DANT --> DREG["Div. Registro"]
    DANT --> DLIT["Div. Asesoría Literaria"]
    DANT --> DCAA["Div. Asesoría de<br/>Antecedentes"]

    style SUBA fill:#16213e,color:#fff,stroke:#0ea5e9,stroke-width:3px
    style DII fill:#1e3a5f,color:#fff,stroke:#0ea5e9
    style DRI fill:#1e3a5f,color:#fff,stroke:#0ea5e9
    style DCI fill:#1e3a5f,color:#fff,stroke:#0ea5e9
    style DANT fill:#1e3a5f,color:#fff,stroke:#0ea5e9
    style DSUB fill:#7f1d1d,color:#fff,stroke:#ef4444
    style DPSI fill:#7f1d1d,color:#fff,stroke:#ef4444
    style DCAA fill:#713f12,color:#fff,stroke:#f59e0b
    style DLIT fill:#713f12,color:#fff,stroke:#f59e0b
    style DELP fill:#064e3b,color:#fff,stroke:#10b981
```

---

## 3. Subsecretaría "B" — Inteligencia Exterior

```mermaid
graph TD
    SUBB["<b>Subsecretaría B</b><br/>Inteligencia Exterior<br/><i>Código: 3</i>"]

    SUBB --> DIE["<b>Dir. Inteligencia Exterior</b><br/><i>B.I.</i>"]
    DIE --> DAM["Dpto. A - Mundial<br/><i>B.I.1.</i>"]
    DAM --> DOCC["Div. Bloque Occidental<br/><i>B.I.1.a.</i>"]
    DAM --> DCOM["Div. Bloque Comunista<br/><i>B.I.1.b.</i>"]
    DIE --> DAL["Dpto. B - América Latina<br/><i>B.I.2.</i>"]
    DAL --> DATL["Div. Área Atlántico"]
    DAL --> DPAC["Div. Área Pacífico"]
    DAL --> DNOR["Div. Área Norte"]
    DAL --> DOINT["Div. Organismos<br/>Internacionales"]
    DIE --> DTE["Dpto. Técnico<br/><i>B.I.3.</i>"]
    DIE --> DSM["<b>Dpto. Subversión Mundial</b><br/><i>B.I.4.</i>"]

    SUBB --> DRE["<b>Dir. Reunión Exterior</b><br/><i>B.II.</i>"]
    DRE --> DDLG["Dpto. C - Delegados<br/><i>B.II.1.</i>"]
    DDLG --> DDP["Div. Delegados Propios"]
    DDLG --> DDE["Div. Delegados Extranjeros"]
    DRE --> DESC["Dpto. D - Escucha y<br/>Criptografía<br/><i>B.II.2.</i>"]
    DESC --> DCRI["Div. Criptoanálisis"]
    DESC --> DESCU["Div. Escucha"]
    DRE --> DGOP["Dpto. G - Operaciones<br/><i>B.II.3.</i>"]
    DGOP --> DIVOP["Div. Operaciones<br/><i>Ops. especiales en exterior</i>"]

    style SUBB fill:#16213e,color:#fff,stroke:#0ea5e9,stroke-width:3px
    style DIE fill:#1e3a5f,color:#fff,stroke:#0ea5e9
    style DRE fill:#1e3a5f,color:#fff,stroke:#0ea5e9
    style DSM fill:#7f1d1d,color:#fff,stroke:#ef4444
    style DESC fill:#4a1d96,color:#fff,stroke:#8b5cf6
    style DIVOP fill:#7f1d1d,color:#fff,stroke:#ef4444
```

---

## 4. Subsecretaría "C" — Apoyo y Dirección de Comunicación Social

```mermaid
graph TD
    SUBC["<b>Subsecretaría C</b><br/>Apoyo Logístico<br/><i>Código: 9</i>"]

    SUBC --> DPER["Dpto. Personal<br/><i>C.-.1.</i>"]
    SUBC --> DSCOM["Dpto. Sistema de<br/>Comunicaciones<br/><i>C.-.2.</i>"]
    DSCOM --> SRAD["Div. Sist. Radioeléctrico"]
    DSCOM --> STEL["Div. Sist. Teleimpresores"]
    DSCOM --> SESC["Div. Sist. de Escucha"]
    DSCOM --> STLF["Div. Sist. Telefónico"]
    DSCOM --> STRA["Central de Tráfico"]

    SUBC --> DAPO["Dir. Apoyo<br/><i>C.I.</i>"]
    DAPO --> DLOG["Div. Logística"]
    DAPO --> DAUT["Div. Automotores"]
    DAPO --> DSAN["Div. Sanidad"]
    DAPO --> DSEG["Div. Seguridad"]
    DAPO --> MGSE["Mesa Gral. Entradas<br/>y Salidas"]
    DAPO --> DIMP["Imprenta"]

    DCS["<b>Dir. Comunicación Social</b>"]
    DCS --> DMCS["<b>Dpto. Medios de<br/>Comunicación Social</b>"]
    DMCS --> VIGMED["Vigilancia de contenido<br/>de medios"]
    DMCS --> BLANCOS["Identificación de<br/>blancos psicológicos"]
    DCS --> DAPS["<b>Dpto. Actividades<br/>Psicológicas</b>"]
    DAPS --> OPSEC["Operaciones secretas"]
    DAPS --> COMCL["Identificación de<br/>comunicadores clave"]

    style SUBC fill:#16213e,color:#fff,stroke:#0ea5e9,stroke-width:3px
    style DCS fill:#16213e,color:#fff,stroke:#f59e0b,stroke-width:3px
    style DMCS fill:#713f12,color:#fff,stroke:#f59e0b
    style DAPS fill:#7f1d1d,color:#fff,stroke:#ef4444
    style OPSEC fill:#7f1d1d,color:#fff,stroke:#ef4444
    style COMCL fill:#7f1d1d,color:#fff,stroke:#ef4444
    style BLANCOS fill:#713f12,color:#fff,stroke:#f59e0b
```

---

## 5. Central Nacional de Inteligencia — Comunidad Informativa

```mermaid
graph TD
    CNI["<b>CENTRAL NACIONAL DE<br/>INTELIGENCIA (CNI)</b><br/><i>Código: 4</i>"]

    CNI --- SGCNI["Secretaría General de la CNI"]
    SGCNI --- CAA["<b>COMISIÓN ASESORA DE<br/>ANTECEDENTES (CAA)</b>"]

    subgraph PERMANENTES ["Miembros Permanentes"]
        SIDE["<b>SIDE</b><br/>Secretaría de Inteligencia<br/>de Estado"]
        B601["<b>Batallón de<br/>Inteligencia 601</b><br/>Jefatura II - Ejército"]
        SIN["<b>Servicio de<br/>Inteligencia Naval</b><br/>Jefatura II - Armada"]
        SIFA["<b>Jefatura II<br/>Fuerza Aérea</b>"]
        SSF["<b>Superintendencia de<br/>Seguridad Federal</b>"]
    end

    subgraph CONTRIBUYENTES ["Miembros Contribuyentes"]
        GN["Dir. Inteligencia<br/>Gendarmería Nacional"]
        PNA["Dir. Inteligencia<br/>Prefectura Naval Argentina"]
        PPBA["Dir. Gral. Inteligencia<br/>Policía Prov. Bs. As."]
    end

    CNI --> PERMANENTES
    CNI -.-> CONTRIBUYENTES

    CAA --- SIDE
    CAA --- B601
    CAA --- SIN
    CAA --- SIFA
    CAA --- SSF
    CAA -.-> GN
    CAA -.-> PNA
    CAA -.-> PPBA

    style CNI fill:#0f3460,color:#fff,stroke:#e94560,stroke-width:3px
    style CAA fill:#7f1d1d,color:#fff,stroke:#ef4444,stroke-width:3px
    style SGCNI fill:#1e3a5f,color:#fff,stroke:#0ea5e9
    style SIDE fill:#16213e,color:#fff,stroke:#0ea5e9
    style B601 fill:#1a1a2e,color:#fff,stroke:#6b7280
    style SIN fill:#1a1a2e,color:#fff,stroke:#6b7280
    style SIFA fill:#1a1a2e,color:#fff,stroke:#6b7280
    style SSF fill:#1a1a2e,color:#fff,stroke:#6b7280
    style GN fill:#374151,color:#fff,stroke:#6b7280
    style PNA fill:#374151,color:#fff,stroke:#6b7280
    style PPBA fill:#374151,color:#fff,stroke:#6b7280
```

---

## 6. Relaciones funcionales — Flujos de información y coordinación

```mermaid
graph LR
    subgraph SIDE_CENTRAL ["SIDE — Sede Central"]
        DII["Dir. Inteligencia<br/>Interior"]
        DRI["Dir. Reunión<br/>Interior"]
        DANT["Dir. Antecedentes"]
        DCS["Dir. Comunicación<br/>Social"]
        DCI["Dir. Contra-<br/>inteligencia"]
        DIE["Dir. Inteligencia<br/>Exterior"]
        DRE["Dir. Reunión<br/>Exterior"]
    end

    subgraph DELEGACIONES ["Delegaciones Provinciales"]
        DBA["Bahía Blanca"]
        DCO["Córdoba"]
        DMZ["Mendoza"]
        DRO["Rosario"]
        DTU["Tucumán"]
        DLP["La Plata"]
        DOTRAS["Corrientes · Mar del Plata<br/>Neuquén · Salta<br/>Formosa · Misiones"]
    end

    subgraph FFAA ["Fuerzas Armadas"]
        JZO["Jefaturas de Zona"]
        JSZ["Jefaturas de Subzona"]
    end

    subgraph EXTERIOR ["Delegaciones Exteriores"]
        DEXT["Delegados propios<br/>en el exterior"]
        REXT["Delegados<br/>extranjeros"]
    end

    subgraph DESTINO ["Destinatarios de Inteligencia"]
        PEN["Poder Ejecutivo<br/>Nacional"]
        MIN["Ministerios"]
        CNI2["CNI"]
    end

    DRI -->|"conduce"| DELEGACIONES
    DELEGACIONES -->|"información"| DRI
    DRI -->|"inteligencia primaria"| DII
    DELEGACIONES -.->|"colaboración<br/>informativa"| FFAA
    FFAA -.->|"sin subordinación"| DELEGACIONES

    DRE -->|"conduce"| EXTERIOR
    EXTERIOR -->|"información"| DRE
    DRE -->|"información"| DIE

    DII -->|"productos de<br/>inteligencia"| DESTINO
    DANT -->|"informes de<br/>antecedentes"| DESTINO
    DCS -->|"inteligencia<br/>mediática"| DESTINO
    DCI -->|"contrainteligencia"| DESTINO
    DIE -->|"inteligencia<br/>exterior"| DESTINO

    DANT -->|"calificación<br/>ideológica"| CAA2["CAA"]

    style DII fill:#1e3a5f,color:#fff
    style DRI fill:#1e3a5f,color:#fff
    style DANT fill:#1e3a5f,color:#fff
    style DCS fill:#1e3a5f,color:#fff
    style DCI fill:#1e3a5f,color:#fff
    style DIE fill:#1e3a5f,color:#fff
    style DRE fill:#1e3a5f,color:#fff
    style PEN fill:#0f3460,color:#fff,stroke:#e94560
    style CNI2 fill:#0f3460,color:#fff,stroke:#e94560
    style CAA2 fill:#7f1d1d,color:#fff,stroke:#ef4444
```

---

## 7. Organizaciones vigiladas — Clasificación de la SIDE

```mermaid
graph TD
    SIDE["<b>SIDE</b><br/>Vigilancia e Inteligencia"]

    subgraph OPM ["ORGANIZACIONES POLÍTICO MARXISTAS<br/>(Aparato Político)"]
        PC["<b>Partido Comunista (PC)</b><br/>Línea soviética · Legal"]
        PST["<b>PST</b><br/>Trotskista · Insurreccional"]
        POT["<b>POT</b><br/>Trotskista · Sin significación"]
        PO["<b>Política Obrera (PO)</b><br/>Trotskista · Escasos militantes"]
        PCR["<b>PCR</b><br/>Maoísta · Pro-China"]
    end

    subgraph BDS ["BANDAS DE DELINCUENTES SUBVERSIVOS<br/>(Aparato Militar)"]
        MONT["<b>MONTONEROS</b><br/>Peronismo revolucionario<br/>Guerra popular prolongada"]
        ERP["<b>PRT-ERP</b><br/>Marxista-leninista<br/>Guerra revolucionaria"]
        OCPO["<b>OCPO</b><br/>Poder Obrero<br/>Marxista-leninista"]
    end

    subgraph COLAT ["ORGANIZACIONES COLATERALES<br/>Y DE FACHADA"]
        FJC["FJC<br/>Juventud Comunista"]
        LADH["LADH<br/>Derechos del Hombre"]
        UMA["UMA<br/>Mujeres Argentinas"]
        CAP["CAP<br/>Consejo por la Paz"]
        MOR["MOR<br/>Orientación Reformista"]
        JSA["JSA<br/>Juventud Socialista"]
        TERS["TERS<br/>Estudiantil Revolucionaria"]
        FAUDI["FAUDI<br/>Universitaria de Izquierda"]
    end

    subgraph DDHH ["ORGANIZACIONES DE DDHH<br/>BAJO VIGILANCIA"]
        MPM["<b>Madres de<br/>Plaza de Mayo</b>"]
        SERPAJ["SERPAJ"]
        MEDH["MEDH"]
        CELS["CELS"]
        CFDDRP["CFDDRP<br/>Familiares de<br/>Desaparecidos"]
        COFAPPEG["COFAPPEG<br/>Familiares de<br/>Presos Políticos"]
    end

    SIDE -->|"produce inteligencia"| OPM
    SIDE -->|"produce inteligencia"| BDS
    SIDE -->|"identifica como<br/>fachadas"| COLAT
    SIDE -->|"vigila y registra"| DDHH

    PC --- FJC
    PC --- LADH
    PC --- UMA
    PC --- CAP
    PC --- MOR
    PST --- JSA
    PO --- TERS
    PCR --- FAUDI

    MONT --- JP["JP · JUP · UES"]
    ERP --- JG["Juventud<br/>Guevarista"]

    style SIDE fill:#0f3460,color:#fff,stroke:#e94560,stroke-width:3px
    style PC fill:#1e3a5f,color:#fff
    style PST fill:#1e3a5f,color:#fff
    style POT fill:#1e3a5f,color:#fff
    style PO fill:#1e3a5f,color:#fff
    style PCR fill:#1e3a5f,color:#fff
    style MONT fill:#7f1d1d,color:#fff,stroke:#ef4444
    style ERP fill:#7f1d1d,color:#fff,stroke:#ef4444
    style OCPO fill:#7f1d1d,color:#fff,stroke:#ef4444
    style MPM fill:#064e3b,color:#fff,stroke:#10b981
    style SERPAJ fill:#064e3b,color:#fff,stroke:#10b981
    style MEDH fill:#064e3b,color:#fff,stroke:#10b981
    style CELS fill:#064e3b,color:#fff,stroke:#10b981
    style CFDDRP fill:#064e3b,color:#fff,stroke:#10b981
    style COFAPPEG fill:#064e3b,color:#fff,stroke:#10b981
```

---

## 8. Sistema de calificación ideológica — Flujo de la CAA

```mermaid
graph TD
    PEDIDO["Pedido de antecedentes<br/><i>Poder Ejecutivo · Ministerios<br/>Organismos nacionales/provinciales</i>"]

    PEDIDO --> REUN["<b>1. Reunión de antecedentes</b><br/>Los servicios de inteligencia<br/>aportan documentación"]

    REUN --> CUAD["<b>2. Cuadernillos</b><br/>Se distribuyen copias a<br/>todos los delegados de la CAA"]

    CUAD --> ESTUDIO["<b>3. Estudio ideológico</b><br/>Delegado designado analiza<br/>los antecedentes"]

    ESTUDIO --> PLENARIO["<b>4. Plenario de la CAA</b><br/>Quórum: 5 miembros<br/>Preside: Sec. Gral. CNI<br/>Votación · Voto definitorio<br/>en caso de empate"]

    PLENARIO --> F1["✅ Sin antecedentes<br/>ideológicos marxistas"]
    PLENARIO --> F2["⚠️ Antecedentes no permiten<br/>considerarlo desfavorablemente"]
    PLENARIO --> F3["⚠️ Algunos antecedentes<br/>marxistas, no insalvables"]
    PLENARIO --> F4["❌ Antecedentes marxistas:<br/>aconsejable NO ingreso<br/>a Administración Pública"]
    PLENARIO --> F5["🔴 Perteneciente a BDS<br/><i>Encuadrado · Periférico<br/>Militante · Aspirante<br/>Combatiente · Circular</i>"]

    F1 --> LEGAJO["<b>5. Legajo del causante</b><br/>Cuadernillo + Estudio +<br/>Conclusión final"]
    F2 --> LEGAJO
    F3 --> LEGAJO
    F4 --> LEGAJO
    F5 --> LEGAJO

    LEGAJO --> MICRO["<b>6. Microfilmación y archivo</b><br/>Dir. Antecedentes (92)<br/>Div. Registro y Archivo"]

    LEGAJO --> SELLO["⚠️ SELLO INDICATIVO:<br/><i>'Este estudio NO tiene<br/>respaldo legal'</i>"]

    style PEDIDO fill:#374151,color:#fff
    style PLENARIO fill:#0f3460,color:#fff,stroke:#e94560,stroke-width:3px
    style F1 fill:#064e3b,color:#fff,stroke:#10b981
    style F2 fill:#713f12,color:#fff,stroke:#f59e0b
    style F3 fill:#713f12,color:#fff,stroke:#f59e0b
    style F4 fill:#7f1d1d,color:#fff,stroke:#ef4444
    style F5 fill:#7f1d1d,color:#fff,stroke:#ef4444,stroke-width:3px
    style SELLO fill:#7f1d1d,color:#fff,stroke:#ef4444
    style LEGAJO fill:#1e3a5f,color:#fff
    style MICRO fill:#1e293b,color:#fff
```

---

## Leyenda

| Color | Significado |
|---|---|
| 🔵 Azul oscuro | Estructura orgánica de la SIDE |
| 🔴 Rojo oscuro | Actividades represivas, persecución ideológica, operaciones secretas |
| 🟡 Ámbar | Vigilancia de medios, censura, asesoría literaria |
| 🟢 Verde | Organizaciones de derechos humanos vigiladas |
| ⬛ Gris | Fuerzas Armadas y de Seguridad, organismos externos |

---

*Fuente: Documentos desclasificados de la SIDE (1973-1983). Ver [REPORTE.md](./REPORTE.md) para el análisis completo.*
