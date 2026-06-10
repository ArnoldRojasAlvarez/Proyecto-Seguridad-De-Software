# Proyecto de Seguridad del Software — Writeups picoCTF

![Retos](https://img.shields.io/badge/retos-54-blue)
![Plataforma](https://img.shields.io/badge/plataforma-picoCTF-2ea44f)
![Curso](https://img.shields.io/badge/curso-IC8071%20TEC-orange)

Proyecto grupal del curso **IC8071 — Seguridad del Software** (Instituto Tecnológico de Costa Rica). Resolvimos y documentamos **54 retos de picoCTF** en cinco categorías, clasificando cada uno según la debilidad explotada (**CWE**) y el patrón de ataque utilizado (**CAPEC**) de MITRE.

📄 Informe completo: [Proyecto.pdf](Proyecto.pdf) · 🌐 [Versión en Notion](https://courageous-silver-86c.notion.site/Proyecto-2cd90cd06e4d80dca39dea7a19475749)

## Equipo

- Fabián Bustos Vindas
- Saymon Porras Briones
- Kevin Pérez Cascante
- Isaac Rojas Robles
- Arnold Jafeth Álvarez Rojas

**Profesora:** Adriana Álvarez Figueroa

## Metodología

Cada writeup (PDF) documenta:

1. **Descripción del reto** y reconocimiento inicial.
2. **Solución paso a paso** con las herramientas y comandos utilizados.
3. **Flag obtenida** como evidencia de la resolución.
4. **Clasificación CWE/CAPEC**: qué debilidad de software se explotó y mediante qué patrón de ataque.

## Retos por categoría

### 🔓 Binary Exploitation (13 writeups)

| Reto | Dificultad | CWE | CAPEC | Autor |
|---|---|---|---|---|
| [format string 0](Binary%20Exploitation/format_string_0_-_Easy_.pdf) | Easy | [CWE-134](https://cwe.mitre.org/data/definitions/134.html) | [CAPEC-135](https://capec.mitre.org/data/definitions/135.html) | Fabián Bustos |
| [PIE TIME](Binary%20Exploitation/PIE_TIME_-_Easy.pdf) | Easy | [CWE-822](https://cwe.mitre.org/data/definitions/822.html) | [CAPEC-129](https://capec.mitre.org/data/definitions/129.html) | Saymon Porras |
| [heap 0](Binary%20Exploitation/heap_0_-_Easy.pdf) | Easy | [CWE-122](https://cwe.mitre.org/data/definitions/122.html) | [CAPEC-100](https://capec.mitre.org/data/definitions/100.html) | Kevin Pérez |
| [CVE-XXXX-XXXX](Binary%20Exploitation/CVE-XXXX-XXXX_-_medium.pdf) | Medium | [CWE-269](https://cwe.mitre.org/data/definitions/269.html) | [CAPEC-242](https://capec.mitre.org/data/definitions/242.html) | Saymon Porras |
| [RPS](Binary%20Exploitation/RPS_-_medium.pdf) | Medium | [CWE-187](https://cwe.mitre.org/data/definitions/187.html) | [CAPEC-248](https://capec.mitre.org/data/definitions/248.html) | Isaac Rojas |
| [What's your input?](Binary%20Exploitation/Whats_your_input_-_medium.pdf) | Medium | [CWE-94](https://cwe.mitre.org/data/definitions/94.html) | [CAPEC-88](https://capec.mitre.org/data/definitions/88.html) | Isaac Rojas |
| [heap 1](Binary%20Exploitation/heap_1_-_medium.pdf) | Medium | [CWE-122](https://cwe.mitre.org/data/definitions/122.html) | [CAPEC-100](https://capec.mitre.org/data/definitions/100.html) | Kevin Pérez |
| [format string 1](Binary%20Exploitation/format_string_1_-_medium.pdf) | Medium | [CWE-134](https://cwe.mitre.org/data/definitions/134.html) | [CAPEC-135](https://capec.mitre.org/data/definitions/135.html) | Fabián Bustos |
| [input injection 1](Binary%20Exploitation/Input_injection_1_-_medium.pdf) | Medium | [CWE-121](https://cwe.mitre.org/data/definitions/121.html) | [CAPEC-100](https://capec.mitre.org/data/definitions/100.html) | Fabián Bustos |
| [function overwrite](Binary%20Exploitation/function_overwrite_-_Hard.pdf) | Hard | [CWE-787](https://cwe.mitre.org/data/definitions/787.html) | [CAPEC-129](https://capec.mitre.org/data/definitions/129.html) | Arnold Álvarez |
| [buffer overflow 3](Binary%20Exploitation/buffer_overflow_3_-_hard.pdf) | Hard | [CWE-121](https://cwe.mitre.org/data/definitions/121.html) | [CAPEC-100](https://capec.mitre.org/data/definitions/100.html) | Fabián Bustos |
| [tic-tac](Binary%20Exploitation/tic-tac_-_Hard.pdf) | Hard | [CWE-367](https://cwe.mitre.org/data/definitions/367.html) | [CAPEC-29](https://capec.mitre.org/data/definitions/29.html) | Arnold Álvarez |
| [Here's a LIBC](Binary%20Exploitation/Heres_a_LIBC_-_Hard.pdf) | Hard | ver writeup | ver writeup | — |

### 🔐 Cryptography (7 writeups)

| Reto | Dificultad | CWE | CAPEC | Autor |
|---|---|---|---|---|
| [Hashcrack](Cryptography/Hashcrack_-_Easy.pdf) | Easy | [CWE-327](https://cwe.mitre.org/data/definitions/327.html) | [CAPEC-112](https://capec.mitre.org/data/definitions/112.html) | Saymon Porras |
| [Mod 26](Cryptography/Mod_26_-_easy.pdf) | Easy | [CWE-327](https://cwe.mitre.org/data/definitions/327.html) | [CAPEC-97](https://capec.mitre.org/data/definitions/97.html) | Isaac Rojas |
| [Vigenère](Cryptography/Vegenere_-_medium.pdf) | Medium | [CWE-327](https://cwe.mitre.org/data/definitions/327.html) | [CAPEC-97](https://capec.mitre.org/data/definitions/97.html) | Saymon Porras |
| [substitution0](Cryptography/substitution0_-_medium.pdf) | Medium | [CWE-326](https://cwe.mitre.org/data/definitions/326.html) | [CAPEC-97](https://capec.mitre.org/data/definitions/97.html) | Isaac Rojas |
| [rotation](Cryptography/rotation_-_medium.pdf) | Medium | [CWE-326](https://cwe.mitre.org/data/definitions/326.html) | [CAPEC-97](https://capec.mitre.org/data/definitions/97.html) | Kevin Pérez |
| [Sum-O-Primes](Cryptography/Sum-O-Primes_-_hard.pdf) | Hard | [CWE-201](https://cwe.mitre.org/data/definitions/201.html) | [CAPEC-97](https://capec.mitre.org/data/definitions/97.html) | Isaac Rojas |
| [college-rowing-team](Cryptography/college-rowing-team_-_Hard.pdf) | Hard | [CWE-780](https://cwe.mitre.org/data/definitions/780.html) | [CAPEC-97](https://capec.mitre.org/data/definitions/97.html) | Arnold Álvarez |

### 🔎 Forensics (7 writeups)

| Reto | Dificultad | CWE | CAPEC | Autor |
|---|---|---|---|---|
| [Hidden in plainsight](Forensics/Hidden_in_plainsight_-_easy.pdf) | Easy | [CWE-312](https://cwe.mitre.org/data/definitions/312.html) | [CAPEC-636](https://capec.mitre.org/data/definitions/636.html) | Isaac Rojas |
| [DISKO 1](Forensics/DISKO_1_-_easy.pdf) | Easy | [CWE-312](https://cwe.mitre.org/data/definitions/312.html) | [CAPEC-37](https://capec.mitre.org/data/definitions/37.html) | Kevin Pérez |
| [Lookey here](Forensics/Lookey_here_-_medium.pdf) | Medium | [CWE-312](https://cwe.mitre.org/data/definitions/312.html) | [CAPEC-37](https://capec.mitre.org/data/definitions/37.html) | Saymon Porras |
| [Enhance!](Forensics/Enhance!_-_medium.pdf) | Medium | [CWE-615](https://cwe.mitre.org/data/definitions/615.html) | [CAPEC-37](https://capec.mitre.org/data/definitions/37.html) | Isaac Rojas |
| [PcapPoisoning](Forensics/PcapPoisoning_-_medium.pdf) | Medium | [CWE-345](https://cwe.mitre.org/data/definitions/345.html) | [CAPEC-594](https://capec.mitre.org/data/definitions/594.html) | Kevin Pérez |
| [WebNet1](Forensics/WebNet1_-_Hard.pdf) | Hard | [CWE-532](https://cwe.mitre.org/data/definitions/532.html) | [CAPEC-169](https://capec.mitre.org/data/definitions/169.html) | Arnold Álvarez |
| [B1g_Mac](Forensics/B1g_Mac_-_hard.pdf) | Hard | [CWE-532](https://cwe.mitre.org/data/definitions/532.html) | [CAPEC-131](https://capec.mitre.org/data/definitions/131.html) | Kevin Pérez |

### ⚙️ Reverse Engineering (13 writeups)

| Reto | Dificultad | CWE | CAPEC | Autor |
|---|---|---|---|---|
| [Flag Hunters](Reverse%20Engineering/Flag_Hunters_-_easy.pdf) | Easy | [CWE-20](https://cwe.mitre.org/data/definitions/20.html) | [CAPEC-248](https://capec.mitre.org/data/definitions/248.html) | Isaac Rojas |
| [vault-door-training](Reverse%20Engineering/vault-door-training_-_easy.pdf) | Easy | [CWE-798](https://cwe.mitre.org/data/definitions/798.html) | [CAPEC-37](https://capec.mitre.org/data/definitions/37.html) | Saymon Porras |
| [Transformation](Reverse%20Engineering/Transformation_-_Easy.pdf) | Easy | [CWE-319](https://cwe.mitre.org/data/definitions/319.html) | [CAPEC-188](https://capec.mitre.org/data/definitions/188.html) | Fabián Bustos |
| [M1n10n'5 53cr37](Reverse%20Engineering/M1n10n5_53cr37_-_medium.pdf) | Medium | [CWE-798](https://cwe.mitre.org/data/definitions/798.html) | [CAPEC-191](https://capec.mitre.org/data/definitions/191.html) | Saymon Porras |
| [Packer](Reverse%20Engineering/Packer_-_medium.pdf) | Medium | [CWE-656](https://cwe.mitre.org/data/definitions/656.html) | [CAPEC-191](https://capec.mitre.org/data/definitions/191.html) | Saymon Porras |
| [vault-door-5](Reverse%20Engineering/vault-door-5_-_medium.pdf) | Medium | [CWE-311](https://cwe.mitre.org/data/definitions/311.html) | [CAPEC-97](https://capec.mitre.org/data/definitions/97.html) | Isaac Rojas |
| [Tap into Hash](Reverse%20Engineering/Tap_into_Hash_-_medium.pdf) | Medium | [CWE-327](https://cwe.mitre.org/data/definitions/327.html) | [CAPEC-97](https://capec.mitre.org/data/definitions/97.html) | Kevin Pérez |
| [Quantum Scrambler](Reverse%20Engineering/Quantum_Scrambler_-_medium.pdf) | Medium | [CWE-532](https://cwe.mitre.org/data/definitions/532.html) | [CAPEC-188](https://capec.mitre.org/data/definitions/188.html) | Fabián Bustos |
| [Bbbbloat](Reverse%20Engineering/bbbbloat_-_medium.pdf) | Medium | [CWE-540](https://cwe.mitre.org/data/definitions/540.html) | [CAPEC-188](https://capec.mitre.org/data/definitions/188.html) | Fabián Bustos |
| [not crypto](Reverse%20Engineering/not_crypto_-_hard.pdf) | Hard | [CWE-798](https://cwe.mitre.org/data/definitions/798.html) | [CAPEC-203](https://capec.mitre.org/data/definitions/203.html) | Kevin Pérez |
| [ARMssembly 2](Reverse%20Engineering/ARMssembly_2_-_Hard.pdf) | Hard | [CWE-656](https://cwe.mitre.org/data/definitions/656.html) | [CAPEC-167](https://capec.mitre.org/data/definitions/167.html) | Saymon Porras |
| [ARMssembly 4](Reverse%20Engineering/ARMssembly_4_-_hard.pdf) | Hard | [CWE-798](https://cwe.mitre.org/data/definitions/798.html) | [CAPEC-188](https://capec.mitre.org/data/definitions/188.html) | Fabián Bustos |
| [OTP Implementation](Reverse%20Engineering/OTP_implementation_-_Hard.pdf) | Hard | [CWE-327](https://cwe.mitre.org/data/definitions/327.html) | [CAPEC-188](https://capec.mitre.org/data/definitions/188.html) | Arnold Álvarez |

### 🌐 Web Exploitation (14 writeups)

| Reto | Dificultad | CWE | CAPEC | Autor |
|---|---|---|---|---|
| [WebDecode](Web%20Exploitation/WebDecode_-_Easy.pdf) | Easy | [CWE-922](https://cwe.mitre.org/data/definitions/922.html) | [CAPEC-169](https://capec.mitre.org/data/definitions/169.html) | Saymon Porras |
| [Crack the Gate 1](Web%20Exploitation/Crack_the_Gate_1_-_easy.pdf) | Easy | [CWE-615](https://cwe.mitre.org/data/definitions/615.html) | [CAPEC-594](https://capec.mitre.org/data/definitions/594.html) | Isaac Rojas |
| [Inspect HTML](Web%20Exploitation/Inspect_HTML_-_Easy.pdf) | Easy | [CWE-615](https://cwe.mitre.org/data/definitions/615.html) | [CAPEC-162](https://capec.mitre.org/data/definitions/162.html) | Kevin Pérez |
| [Cookie Monster Secret Recipe](Web%20Exploitation/Cookie_Monster_Secret_Recipe_-_Easy_.pdf) | Easy | [CWE-565](https://cwe.mitre.org/data/definitions/565.html) | [CAPEC-31](https://capec.mitre.org/data/definitions/31.html) | Fabián Bustos |
| [Forbidden Paths](Web%20Exploitation/Forbidden_Paths_-_medium_.pdf) | Medium | [CWE-22](https://cwe.mitre.org/data/definitions/22.html) | [CAPEC-126](https://capec.mitre.org/data/definitions/126.html) | Kevin Pérez |
| [SOAP](Web%20Exploitation/SOAP_-_medium.pdf) | Medium | [CWE-611](https://cwe.mitre.org/data/definitions/611.html) | [CAPEC-228](https://capec.mitre.org/data/definitions/228.html) | Saymon Porras |
| [Power Cookie](Web%20Exploitation/Power_Cookie_-_medium.pdf) | Medium | [CWE-290](https://cwe.mitre.org/data/definitions/290.html) | [CAPEC-31](https://capec.mitre.org/data/definitions/31.html) | Isaac Rojas |
| [login](Web%20Exploitation/login_-_medium_.pdf) | Medium | [CWE-602](https://cwe.mitre.org/data/definitions/602.html) | [CAPEC-115](https://capec.mitre.org/data/definitions/115.html) | Kevin Pérez |
| [Pachinko](Web%20Exploitation/Pachinko_-_medium_.pdf) | Medium | [CWE-602](https://cwe.mitre.org/data/definitions/602.html) | [CAPEC-21](https://capec.mitre.org/data/definitions/21.html) | Fabián Bustos |
| [Trickster](Web%20Exploitation/Trickster_-_medium.pdf) | Medium | [CWE-434](https://cwe.mitre.org/data/definitions/434.html) | [CAPEC-17](https://capec.mitre.org/data/definitions/17.html) | Fabián Bustos |
| [Some Assembly Required 4](Web%20Exploitation/Some_Assembly_Required_4_-_Hard.pdf) | Hard | [CWE-522](https://cwe.mitre.org/data/definitions/522.html) | [CAPEC-187](https://capec.mitre.org/data/definitions/187.html) | Arnold Álvarez |
| [noted](Web%20Exploitation/noted_-_hard_.pdf) | Hard | [CWE-284](https://cwe.mitre.org/data/definitions/284.html) | [CAPEC-592](https://capec.mitre.org/data/definitions/592.html) | Fabián Bustos |
| [X marks the spot](Web%20Exploitation/X_marks_the_spot_-_hard.pdf) | Hard | [CWE-91](https://cwe.mitre.org/data/definitions/91.html) | [CAPEC-83](https://capec.mitre.org/data/definitions/83.html) | Isaac Rojas |
| [Java Script Kiddie](Web%20Exploitation/Java_Script_Kiddie_-_Hard.pdf) | Hard | [CWE-327](https://cwe.mitre.org/data/definitions/327.html) | [CAPEC-20](https://capec.mitre.org/data/definitions/20.html) | Saymon Porras |

> **Nota:** el reto *Cache Me Outside* (Binary Exploitation, Hard) se analizó en el informe pero no fue completado, por lo que no tiene writeup. Las flags y el procedimiento detallado de cada reto están documentados dentro de cada PDF.

## Estructura del repositorio

```
├── Binary Exploitation/    # 13 writeups (overflow, format string, heap, TOCTOU, ret2libc)
├── Cryptography/           # 7 writeups (cifrados clásicos, hashes, RSA)
├── Forensics/              # 7 writeups (esteganografía, análisis de discos y PCAP)
├── Reverse Engineering/    # 13 writeups (desensamblado, ARM, Java, packers)
├── Web Exploitation/       # 14 writeups (cookies, XSS, XXE, path traversal, XPath)
├── Proyecto.pdf            # Informe completo con la tabla resumen CWE/CAPEC
└── README.md
```

## Aprendizajes clave

- **Clasificación de debilidades**: mapear cada explotación a su CWE ayuda a entender la causa raíz del fallo en el software, no solo el truco para resolver el reto.
- **Patrones de ataque**: los CAPEC muestran cómo un atacante real estructura la ofensiva (fuerza bruta, criptoanálisis, inyección, manipulación de punteros, etc.).
- **Amplitud técnica**: el proyecto cubre desde explotación binaria de bajo nivel (heap, PIE, canaries) hasta vulnerabilidades web modernas (XXE, stored XSS, subida de archivos peligrosos).

---

*Proyecto académico con fines educativos. Los retos pertenecen a [picoCTF](https://picoctf.org/), plataforma de aprendizaje de ciberseguridad de Carnegie Mellon University.*
