# Experiência Azure AI: Análise de Sentimentos e Transcrição de Áudio

## Visão Geral
Este projeto demonstra uma experiência simples utilizando dois serviços do Azure:
- **Language Studio**: análise de sentimentos em textos (positivo, neutro, negativo).
- **Speech Studio**: transcrição de áudio em texto (speech-to-text).

## Pré-requisitos
- Conta ativa no Azure (gratuita ou paga).
- Um Resource Group criado.
- Recursos de Cognitive Services:
  - **Language Service** (para análise de sentimentos).
  - **Speech Service** (para transcrição de áudio).

## Passos

### 1. Language Studio - Análise de Sentimentos
1. Acesse [Language Studio](https://language.cognitive.azure.com/).
2. Selecione **Análise de Sentimentos**.
3. Insira um texto de exemplo (ex.: *"O hotel era limpo, mas o atendimento foi ruim."*).
4. Execute a análise.
5. Observe o resultado com os escores de **positivo**, **neutro** e **negativo**.

### 2. Speech Studio - Transcrição de Áudio
1. Acesse [Speech Studio](https://speech.microsoft.com/).
2. Selecione **Speech-to-Text**.
3. Faça upload de um arquivo de áudio curto (WAV ou MP3).
4. Execute a transcrição.
5. Confira o texto gerado e a precisão.

## Exemplos de Resultados
- **Análise de Sentimentos**:  
  Entrada: *"Gostei da comida, mas o serviço foi lento."*  
  Saída: Positivo: 0.70 | Neutro: 0.15 | Negativo: 0.15  

- **Transcrição de Áudio**:  
  Entrada: áudio dizendo *"Olá, bem-vindo à demonstração do Azure AI."*  
  Saída: `"Olá, bem-vindo à demonstração do Azure AI."`

## Observações
- O plano gratuito (F0) possui limites mensais de uso.
- Para cenários de produção, utilize o plano **S0 (Standard)**.
- Verifique sempre a região suportada para cada serviço.

## Documentação
- [Language Studio](https://learn.microsoft.com/azure/cognitive-services/language-service/overview)  
- [Speech Studio](https://learn.microsoft.com/azure/cognitive-services/speech-service/overview)
