# Validação — AirConnect 0.5.1

- Interface WPF e instalador Inno Setup compilados com sucesso.
- Bonjour x64 obtido diretamente do servidor da Apple; SHA-256 conferido e assinatura digital Apple válida.
- O instalador verifica serviço Bonjour e dnssd.dll x64 antes de baixar a dependência.
- Download ou hash inválido, cancelamento de elevação, falha MSI e reinicialização necessária possuem tratamento em PT-BR/EN.
- Este PC já possui Bonjour. A instalação em um Windows sem Bonjour e a interação com UAC ainda precisam de teste em uma máquina limpa.
- Não foi realizado novo teste físico de AirPlay com iPhone nesta correção. O receptor nativo permanece o mesmo da versão anterior.
- Atualização local concluída com código de saída 0; executável instalado informa versão 0.5.1.0. Bonjour existente preservado, sem reinicialização solicitada.
