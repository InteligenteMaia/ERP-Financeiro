graph TB
    subgraph "Empresa"
        EMPRESARIO[👤 Empresário/Gestor<br/>Pessoa]
        CONTADOR[👤 Contador<br/>Pessoa]
        FUNCIONARIO[👤 Funcionário<br/>Pessoa]
    end
    
    SISTEMA[📊 TudoGestão+ Desktop<br/>Sistema ERP Offline]
    
    subgraph "Governo"
        SEFAZ[🏛️ SEFAZ-SP<br/>Sistema Fiscal]
        RF[🏛️ Receita Federal<br/>Consultas CNPJ]
        PREFEITURA[🏛️ Prefeitura SP<br/>ISS e Taxas]
    end
    
    subgraph "Integrações"
        BANCO[🏦 Bancos<br/>Extratos OFX]
        WHATSAPP[📱 WhatsApp<br/>Notificações]
        EMAIL[📧 Email<br/>Relatórios]
        BACKUP[☁️ Google Drive<br/>Backup Opcional]
    end
    
    EMPRESARIO -->|"Gestão completa<br/>Decisões estratégicas"| SISTEMA
    CONTADOR -->|"Consulta relatórios<br/>Validação fiscal"| SISTEMA
    FUNCIONARIO -->|"Operações diárias<br/>Vendas e estoque"| SISTEMA
    
    SISTEMA -->|"NFe/NFCe/NFSe<br/>Transmissão XML"| SEFAZ
    SISTEMA -->|"Consulta CNPJ<br/>Situação cadastral"| RF
    SISTEMA -->|"Guias ISS<br/>Taxas municipais"| PREFEITURA
    
    BANCO -->|"Importa OFX<br/>Conciliação"| SISTEMA
    SISTEMA -->|"Envia cobranças<br/>Notificações"| WHATSAPP
    SISTEMA -->|"Envia relatórios<br/>Backup dados"| EMAIL
    SISTEMA <-->|"Sincronização<br/>Opcional"| BACKUP
    
    style SISTEMA fill:#007AFF,stroke:#0051D5,color:#fff,stroke-width:3px
