# nathan-health-saas-design

# Nathan Health: Inteligência de Dados na Gestão Clínica

Este repositório documenta o design system, a arquitetura de informação e os protótipos interativos (via código) do **Nathan Health**, uma plataforma clínica integrada (SaaS) desenvolvida para reduzir o absenteísmo e centralizar a tomada de decisão de gestores médicos.

## 🎯 O Problema de Negócio
Clínicas médicas no Brasil enfrentam uma taxa de no-show (absenteísmo) de 38,6%, o que drena entre 15% e 30% do faturamento bruto. Através de pesquisa qualitativa (shadowing e entrevistas), identifiquei que a raiz do problema é a **dispersão de dados**. Médicos e gestores alternam entre múltiplas abas para consolidar uma única informação.

## 💡 A Solução (HMW)
*"Como poderíamos centralizar indicadores críticos para que a gestora (Dra. Ana Lívia) tome decisões seguras em menos de 30 segundos?"*

Para resolver isso, o design foi construído sobre dois pilares:
1. **Glanceable UI:** Um dashboard com hierarquia visual clara, onde os KPIs críticos (Consultas, Pacientes Ativos, Exames Pendentes) são lidos em 3 segundos.
2. **Agente Nathan AI:** Uma IA contextual que atua como copilota, analisando dados complexos e sugerindo ações proativas (ex: alertas de estoque ou retornos de pacientes).

## 🎨 Estrutura do Projeto
* **Pesquisa e Discovery:** Mapeamento de dores (No-show, Gestão de Estoque, Comunicação).
* **Design System:** Tokens de cores, tipografia e componentes (UI focada em produtividade).
* **Protótipo Front-end:** Elementos de interface construídos (HTML/CSS/JS) para testar a fluidez dos fluxos de agendamento e visualização de laudos.

## 🚀 Próximos Passos no Protótipo
Utilizo ferramentas de IA (como Claude Artifacts) para transformar os componentes do Figma em código funcional, permitindo validar a experiência do usuário e a lógica de dados sem depender de uma equipe de front-end dedicada.
