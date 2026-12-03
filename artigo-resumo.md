# Resumo do artigo

## Otimização do atendimento e suporte técnico corporativo utilizando arquitetura RAG e bancos de dados vetoriais

Empresas industriais e de tecnologia acumulam manuais, procedimentos, normas e registros de suporte em diferentes formatos e repositórios. Quando essa documentação é difícil de localizar, a equipe pode depender de especialistas ou consultar instruções desatualizadas, aumentando o tempo de atendimento e o risco de decisões incorretas. Grandes Modelos de Linguagem (LLMs) podem interpretar perguntas e sintetizar informações, mas, sem acesso controlado às fontes corporativas, podem gerar respostas plausíveis sem evidência suficiente.

Este trabalho propõe desenvolver e avaliar um sistema de suporte técnico baseado em *Retrieval-Augmented Generation* (RAG). A arquitetura recupera trechos relevantes de uma base documental e os fornece como contexto ao LLM que redige a resposta (Lewis et al., 2020). O protótipo deverá processar documentos PDF com LangChain, gerar *embeddings*, indexá-los no ChromaDB e apresentar respostas acompanhadas de referências à fonte, à página e aos metadados disponíveis (LangChain, s.d.; Chroma, s.d.).

Por exemplo, diante de uma pergunta sobre um código de erro, o sistema deverá localizar o trecho que descreve esse código e indicar o manual e a página usados, em vez de responder apenas com base no conhecimento geral do modelo. Uma pergunta formulada com termos diferentes dos empregados no documento — como “motor sem força” em vez de “perda de potência” — permitirá avaliar se a busca semântica encontra evidências relacionadas. Já uma pergunta sobre equipamento ou procedimento ausente da base deverá resultar em uma declaração de insuficiência e, quando necessário, no encaminhamento a um especialista, não em uma instrução inventada.

Como exemplo de teste, pode-se perguntar: “O que o manual recomenda verificar quando o equipamento [modelo] apresenta o código E-104?”. Se a base contiver uma orientação aplicável, a resposta deverá resumir somente as verificações descritas e identificar o documento, a página e a revisão correspondentes. Os identificadores entre colchetes e o código são ilustrativos: não representam um equipamento nem um procedimento real. Se o código não constar dos documentos autorizados, a resposta adequada será informar que não foi encontrada evidência suficiente e recomendar a consulta a um profissional responsável, em vez de sugerir etapas por suposição.

Para reduzir o risco de recuperar conteúdo inadequado, a consulta deverá considerar metadados como equipamento, versão, vigência e nível de acesso. Se documentos aplicáveis apresentarem instruções conflitantes, ou se a evidência não sustentar a resposta, o sistema deverá explicitar a limitação e solicitar validação humana. A ferramenta será tratada como apoio à localização de conhecimento e à tomada de decisão, sem substituir normas de segurança nem autorizar intervenções.

A avaliação comparará o RAG com uma busca lexical convencional, aplicada ao mesmo conjunto de documentos e de perguntas. Os testes incluirão consultas com sinônimos, identificadores técnicos, informações distribuídas em mais de um trecho e casos sem resposta documental. O RAGAS apoiará a mensuração da fidelidade das respostas, da relevância e da qualidade do contexto recuperado (Es et al., 2023). Também serão observados tempo de busca e resposta, qualidade das citações, abstenções adequadas e avaliações humanas de correção, completude, clareza e segurança.

Como a geração depende da qualidade dos documentos, da extração de texto e da recuperação, a arquitetura RAG não garante, por si só, respostas verdadeiras. O estudo também considerará limitações como documentos desatualizados, tabelas ou diagramas extraídos incorretamente e fragmentos que separem uma instrução de suas condições. Espera-se identificar em que situações a abordagem pode reduzir o esforço para localizar procedimentos sem comprometer a rastreabilidade, bem como os controles e a supervisão necessários para seu uso responsável em suporte técnico corporativo.

**Palavras-chave:** Inteligência Artificial; *Retrieval-Augmented Generation*; banco de dados vetorial; suporte técnico; LangChain.

## Referências

CHROMA. *Chroma documentation: the AI-native open-source embedding database*. Disponível em: <https://docs.trychroma.com/>. Acesso em: 9 out. 2026.

ES, Shahul et al. *RAGAS: automated evaluation of retrieval augmented generation*. arXiv preprint arXiv:2309.15217, 2023. Disponível em: <https://arxiv.org/abs/2309.15217>.

LANGCHAIN. *LangChain documentation*. Disponível em: <https://python.langchain.com/docs/>. Acesso em: 9 out. 2026.

LEWIS, Patrick et al. Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems*, v. 33, p. 9459–9474, 2020.
