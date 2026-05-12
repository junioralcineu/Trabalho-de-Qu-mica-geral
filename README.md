# Molecular Mechanism Explorer

Laboratório virtual interativo de Química Geral desenvolvido como trabalho acadêmico.

**Orientação:** Professora Doutora Maira Magini  
**Autor:** Alcineu Junior Silva dos Santos  
**Instituição:** UFRJ · Macaé

---

## Sobre o projeto

Aplicação web interativa que explora reações químicas por meio de animações e simulações em tempo real. O conteúdo é dividido em três capítulos:

### Capítulo I — Equilíbrio Ácido-Base
Comparação visual das três teorias históricas com animações SVG interativas:
- **Arrhenius (1884):** ionização do HCl em água
- **Brønsted-Lowry (1923):** transferência de próton H⁺ entre NH₃ e H₂O
- **Lewis (1923):** doação de par eletrônico na formação do aduto F₃B–NH₃

### Capítulo II — Oxidação-Redução
Simulação da combustão do magnésio (2Mg + O₂ → 2MgO) com:
- Partículas de luz representando elétrons em transferência
- Leitura dinâmica do Número de Oxidação (Nox) em tempo real
- Barra de energia liberada (ΔH ≈ −601 kJ/mol)

### Capítulo III — Fotoiniciação por par redox
Simulação do mecanismo de fotopolimerização do MMA pela tionina/amina, baseado na pesquisa de doutorado da Profª Drª Maira Magini (USP):
- Transferência de elétron: Th* + R₃N → Th•⁻ + R₃N•⁺
- Desprotonação ácido-base: R₃N•⁺ → R₂N–C•(H)R + H⁺
- Controle de pH, intensidade de luz, tipo de amina (TEA/TEOA) e meio (homogêneo/micelar SDS)
- Curva cinética Rp × pH em tempo real

---

## Como usar

Abra o arquivo `Molecular_Explorer.html` diretamente no navegador — não precisa de servidor ou instalação.

---

## Tecnologias

- React 18 (via CDN)
- Babel Standalone (JSX no browser)
- SVG animado
- CSS puro (sem frameworks externos)
