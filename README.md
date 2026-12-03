# Central de Monitoramento Logístico

Atividade prática de Distribuição. A transportadora fictícia TransLog acompanha a carga TRL-2026-001, de Teresina a Parnaíba, no Piauí.

| Material | Arquivo |
| --- | --- |
| Painel, histórico, comparação e mensagem ao cliente | [Planilha do Excel](planilha/Painel_de_Rastreamento.xlsx) |
| Apresentação de cinco páginas | [PowerPoint editável](apresentacao/Apresentacao_TransLog.pptx) · [PDF](apresentacao/Apresentacao_TransLog.pdf) |
| Instruções de trajeto do Google Maps | [Rota original](evidencias/01-rota-original.jpg) · [Rota alternativa](evidencias/02-rota-alternativa.jpg) |
| Registro da planilha após a ocorrência | [Painel atualizado](evidencias/03-painel-atualizado.png) |

## Como usar a planilha

1. Abra o arquivo no Excel e preencha os campos azuis da aba **Painel**.
2. Registre cada atualização em **Movimentações** com data e hora, local e situação. Nos alertas, informe apenas o atraso adicional de cada ocorrência. O painel busca o registro mais recente pela data e hora.
3. Consulte **Rotas** para comparar as estimativas do percurso completo. Ao trocar de rota ou revisar a previsão com base na posição atual, informe no **Painel** a data e a hora da revisão e os minutos restantes. A partir daí, a fórmula soma os atrasos registrados depois da revisão.
4. Confira a previsão e copie o texto da aba **Cliente**. Para encerrar a operação, registre a entrega em **Movimentações** com o horário real.

Na consulta de 03/12/2026, o Google Maps indicou 338 km e 5h01 pela BR-343. A alternativa tinha 342 km e 4h55. A decisão simulada foi manter a BR-343 após o registro do caminhão em Piripiri. Com 30 minutos de atraso simulado, a previsão passou de 12h01 para 12h31. Os prints mostram os painéis de instruções e estimativas. A camada gráfica do mapa ficou indisponível no navegador.

## Colaboração

O responsável pelo repositório pode convidar a equipe em **Settings → Collaborators**. Para propor alterações, abra uma branch e um pull request. Combinem quem edita a planilha e a apresentação por vez, pois o Git não combina alterações feitas dentro desses arquivos. Preencham a equipe e os integrantes na capa.
