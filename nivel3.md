graph LR
    subgraph "Módulo Fiscal - Componentes"
        subgraph "Interface Components"
            NFE_FORM[📝 NFe Form<br/>Dados da Nota]
            NFE_LIST[📋 NFe List<br/>Notas Emitidas]
            TAX_CALC[🧮 Tax Calculator<br/>Cálculo Impostos]
            SPED_GEN[📊 SPED Generator<br/>Arquivos Fiscais]
        end
        
        subgraph "Business Components"
            NFE_SERVICE[⚙️ NFe Service<br/>Lógica de Emissão]
            TAX_SERVICE[⚙️ Tax Service<br/>Regras Tributárias]
            VALID_SERVICE[✅ Validation<br/>Validação Schemas]
            
        end
        
        subgraph "Integration Components"
            XML_BUILDER[🔧 XML Builder<br/>Geração XML]
            SIGNER[🔐 XML Signer<br/>Assinatura Digital]
            TRANSMITTER[📡 Transmitter<br/>Envio SEFAZ]
            STATUS_MON[📊 Status Monitor<br/>Acompanhamento]
        end
        
        subgraph "Data Components"
            NFE_REPO[💾 NFe Repository<br/>Persistência]
            CERT_STORE[🔑 Certificate Store<br/>Certificados A1]
            XML_STORE[📁 XML Storage<br/>Arquivos XML]
            LOG_AUDIT[📝 Audit Log<br/>Rastreabilidade]
        end
    end
    
    NFE_FORM --> NFE_SERVICE
    NFE_SERVICE --> XML_BUILDER
    XML_BUILDER --> SIGNER
    SIGNER --> TRANSMITTER
    TRANSMITTER --> STATUS_MON
    
    NFE_SERVICE --> VALID_SERVICE
    NFE_SERVICE --> NFE_REPO
    
    TAX_CALC --> TAX_SERVICE
    TAX_SERVICE --> NFE_SERVICE
    
    SIGNER --> CERT_STORE
    XML_BUILDER --> XML_STORE
    TRANSMITTER --> LOG_AUDIT
    
    STATUS_MON --> NFE_LIST
    NFE_LIST --> NFE_REPO
    
    SPED_GEN --> NFE_REPO
    SPED_GEN --> XML_STORE
