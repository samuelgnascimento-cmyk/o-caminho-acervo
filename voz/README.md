# Vozes do Davarum

Pacotes baixados sob demanda pelo motor de voz do aplicativo (`src/lib/voz` no repositório do app). Nada disso vai dentro do instalador.

- `phonon-40m-ml/`: Phonon 40m multilíngue (Gradium, 2026), português, inglês, francês, alemão e espanhol num só modelo. Arquivos copiados sem alteração de `gradium/phonon-40m-multilingual` (revisão a411985d), via `empyrealworks/Phonon-40M-multilingual`. Licença CC BY-NC 4.0 (`LICENSE`, `NOTICE`). SHA-256 do `model.q8.gguf`: `96fa067813244e0c6c5997b98ec2596b65ec8574b14916b48e97db056ff97e27`.
- `vozes/`: 39 vozes do catálogo `gradium/phonon-voices` (Apache 2.0, `vozes/LICENSE`), 12 em português do Brasil e 27 em inglês, cada uma com o nome do `voice_id` do catálogo.

O app tenta este espelho primeiro e, se ele não responder, a cópia no Hugging Face.
