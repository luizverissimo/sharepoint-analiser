---
name: inspecionar-exportacao-sharepoint
description: Levanta evidências para revisar páginas do SharePoint exportadas em PDF ou HTML ou fornecidas como capturas. Localiza seções e diferencia limitações da exportação de problemas da página publicada.
---

# Inspecionar exportação de página do SharePoint

- Registre formato, título, quantidade de páginas ou imagens e recorte recebido. Em PDF, use ferramentas locais como `pdfinfo` e `pdftotext -layout` quando disponíveis. Preserve quebras de página para localizar achados.
- Confronte o texto com a renderização quando a conclusão depender de hierarquia, tabelas, figuras, sobreposição ou espaços em branco. Em PDF digitalizado, use OCR local se disponível e revise trechos duvidosos contra a imagem.
- Desconsidere cabeçalhos, URLs truncadas, numeração e rodapés repetitivos do navegador na leitura do conteúdo. Mantenha a paginação para citação.
- Localize diagramas, imagens, anexos, links e elementos interativos. Diferencie presença da legenda, visibilidade do conteúdo e verificação do destino. Em figuras aparentemente vazias, registre página e legenda e atribua a constatação ao arquivo observado.
- Registre numa lista de evidências a seção, localização, observação e limite. Marque como não verificáveis no material condições como permissões, versões atuais, texto alternativo, navegação por teclado e componentes dinâmicos quando dependerem da página publicada.
- Use somente fontes e ferramentas autorizadas. Preserve a entrada original e evite incluir no relatório nomes, contatos e caminhos internos quando a evidência puder ser demonstrada sem eles.
