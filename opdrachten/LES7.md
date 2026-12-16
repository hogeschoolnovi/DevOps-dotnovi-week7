# Les 7 – Infrastructure as Code met Terraform

## Inleiding

In eerdere lessen heb je de Azure-infrastructuur voor je dotNOVI-applicatie handmatig ingericht. Stel dat je dezelfde infrastructuur opnieuw wilt realiseren voor een test- of acceptatieomgeving. Met Terraform kun je deze infrastructuur in code vastleggen en het aanmaken ervan automatiseren.

Om hiermee te oefenen, realiseer je een eenvoudige deploymentarchitectuur met Terraform, bestaande uit:

- Een Azure Container Apps Environment.
- Een Azure Container App met een publiek NGINX-container-image.

Je gebruikt hiervoor je bestaande Azure Resource Group. Je maakt afzonderlijke resources aan, zodat je kunt experimenteren zonder je bestaande dotNOVI-deployment te beïnvloeden.

De kennis die je tijdens deze opdracht opdoet, kun je vervolgens toepassen op de infrastructuur van je eigen applicatie. Je zou Terraform uiteindelijk ook kunnen integreren in een afzonderlijke infrastructuurpipeline.

Loop je tijdens de opdracht ergens tegenaan? Bekijk dan eerst het onderdeel [Troubleshooting](#troubleshooting).

## Voorbereiding

Deze opdracht is geschikt voor zowel Azure Labs als een eigen Azure-account. Volg dezelfde challenges en let op de aanwijzingen voor jouw onderwijsomgeving.

### Azure Cloud Shell configureren

1. Open de [Azure Portal](https://portal.azure.com).
2. Open Azure Cloud Shell via het terminalicoon rechtsboven.
3. Selecteer PowerShell.
4. Wanneer je nog geen persistente opslag hebt gekoppeld, selecteer je **Mount storage account**.
5. Selecteer je Azure-subscription en klik op **Apply**.
6. Kies afhankelijk van je onderwijsomgeving:
   - **Azure Labs:** kies **Select existing storage account** en selecteer het Storage Account en de fileshare die de beheerder aan jou heeft toegewezen.
   - **Eigen Azure-account:** selecteer je bestaande Storage Account en fileshare, of laat Azure een Storage Account voor je aanmaken wanneer je nog geen Cloud Shell-opslag hebt.

Heb je eerder Cloud Shell zonder persistente opslag gebruikt? Ga dan naar **Settings > Reset User Settings** om de opslagconfiguratie opnieuw te doorlopen. Dit is niet nodig wanneer je al over de juiste persistente opslag beschikt.

**Belangrijk:** gebruik geen tijdelijke Cloud Shell-sessie zonder opslag. Je hebt persistente opslag nodig om je Terraform-configuratie en state te bewaren.

Meer informatie:

- [Cloud Shell configureren met bestaande opslag](https://learn.microsoft.com/en-us/azure/cloud-shell/get-started/existing-storage)
- [Cloud Shell configureren met nieuwe opslag](https://learn.microsoft.com/en-us/azure/cloud-shell/get-started/new-storage)

### Controleer je Azure-omgeving

1. Controleer of Terraform beschikbaar is:

   ```powershell
   terraform version
   ```

   Deze opdracht is getest met Terraform v1.17.0.

2. Controleer welke Azure-subscription actief is:

   ```powershell
   az account show --output table
   ```

3. Bekijk de beschikbare Resource Groups:

   ```powershell
   az group list --output table
   ```

4. Noteer je subscription-ID en de naam van je eigen Resource Group. Deze gegevens heb je straks nodig bij het configureren van Terraform.
   - **Azure Labs:** gebruik uitsluitend je vooraf toegewezen Resource Group binnen Education - Azure Labs.
   - **Eigen Azure-account:** gebruik de bestaande Resource Group uit les 5 (`rg-dotnovi-lab`, of de naam die je destijds hebt gekozen).

### Maak je Terraform-project en bestanden aan

1. Controleer of je persistente Cloud Shell-opslag beschikbaar is:

   ```powershell
   Get-CloudDrive
   ```

   Controleer of het commando informatie toont over het gekoppelde Storage Account en de fileshare. Ga niet verder wanneer er geen persistente opslag beschikbaar is.

2. Maak een directory aan voor deze opdracht:

   ```powershell
   New-Item -ItemType Directory -Path "$HOME/clouddrive/terraform-les7" -Force
   Set-Location "$HOME/clouddrive/terraform-les7"
   ```

   **Belangrijk:** werk rechtstreeks vanuit `$HOME/clouddrive`. Wanneer je rechtstreeks vanuit `$HOME` werkt, kan Terraform problemen ondervinden bij het uitlezen van providerbestanden.

3. Maak de volgende bestanden aan:

   ```text
   terraform-les7/
   ├── main.tf
   ├── terraform.tfvars
   └── .gitignore
   ```

   Weet je niet hoe je bestanden aanmaakt en bewerkt vanuit Cloud Shell? Bekijk dan de [hints onderaan deze opdracht](#hints--werken-met-bestanden-in-cloud-shell).

4. Voeg het volgende toe aan `.gitignore`:

   ```gitignore
   .terraform/
   *.tfstate
   *.tfstate.*
   *.tfvars
   *.tfplan
   ```

   Het bestand `.terraform.lock.hcl`, dat Terraform later aanmaakt, hoort wel in Git wanneer je de configuratie onder versiebeheer brengt.

## Challenge 1 – Configureer Terraform

In deze challenge configureer je Terraform zodat het verbinding kan maken met Azure en gebruik kan maken van je bestaande Resource Group.

1. Voeg onderstaande basisconfiguratie toe aan `main.tf`:

   ```hcl
   terraform {
     required_providers {
       azurerm = {
         source  = "hashicorp/azurerm"
         version = "4.81.0"
       }
     }
   }

   provider "azurerm" {
     features {}

     subscription_id                 = var.subscription_id
     resource_provider_registrations = "none"
   }
   ```

   Met deze configuratie gebruik je AzureRM versie 4.81.0. Laat `resource_provider_registrations = "none"` staan. Hiermee schakel je automatische registratie van Azure resource providers door Terraform uit.

   - **Azure Labs:** de benodigde resource providers zijn al geregistreerd. Je hoeft hiervoor niets te doen.
   - **Eigen Azure-account:** als je les 5 in dezelfde subscription hebt uitgevoerd, zijn de benodigde resource providers waarschijnlijk al geregistreerd. Krijg je later een foutmelding zoals `MissingSubscriptionRegistration`? Registreer dan alleen de ontbrekende provider in je eigen subscription. Voor Container Apps is dit bijvoorbeeld `Microsoft.App`:

     ```powershell
     az provider register --namespace Microsoft.App --wait
     ```

     Vervang `Microsoft.App` indien nodig door de namespace uit de foutmelding. Raadpleeg de [Azure-documentatie over resource provider-registratie](https://learn.microsoft.com/en-us/azure/azure-resource-manager/troubleshooting/error-register-resource-provider). Voer dit commando niet uit binnen Azure Labs.

2. Declareer de volgende variabelen in `main.tf`, zoals tijdens de docentdemonstratie is voorgedaan:

   | Variabele | Type | Standaardwaarde |
   |---|---|---|
   | `subscription_id` | string | Geen |
   | `resource_group_name` | string | Geen |
   | `location` | string | `northeurope` |

   Gebruik indien nodig de [Terraform-documentatie over input variables](https://developer.hashicorp.com/terraform/language/values/variables).

3. Geef in `terraform.tfvars` de waarden op voor je subscription-ID en Resource Group. Gebruik je een eigen Azure-account en is North Europe niet beschikbaar voor Container Apps? Geef dan ook een andere beschikbare regio op via de variabele `location`, bijvoorbeeld `westeurope`.

4. Voeg aan `main.tf` een data source toe waarmee Terraform je bestaande Resource Group uitleest.

5. Gebruik de [documentatie van de Resource Group data source](https://registry.terraform.io/providers/hashicorp/azurerm/4.81.0/docs/data-sources/resource_group) om uit te zoeken:

   - Hoe je het `data`-blok schrijft (Example Usage).
   - Welke argumenten je moet meegeven (Argument Reference).
   - Welke eigenschappen je vervolgens kunt gebruiken bij het configureren van andere resources (Attributes Reference).

   Gebruik de variabele `resource_group_name` om aan te geven welke Resource Group Terraform moet uitlezen.

6. Initialiseer en controleer je configuratie:

   ```powershell
   terraform init
   terraform fmt
   terraform validate
   ```

   Los eventuele configuratiefouten op voordat je verdergaat.

**Vraag:** Waarom gebruiken we een data source voor de Resource Group en geen resource?

## Challenge 2 – Beschrijf je Azure-infrastructuur

In deze challenge beschrijf je de infrastructuur die Terraform straks moet aanmaken.

Gebruik hiervoor de documentatie van de [AzureRM-provider in de Terraform Registry](https://registry.terraform.io/providers/hashicorp/azurerm/4.81.0/docs). Bekijk bij iedere resource de voorbeeldconfiguratie, de beschikbare argumenten en de eigenschappen die je kunt uitlezen.

### Container Apps Environment

1. Voeg een resource van het type `azurerm_container_app_environment` toe aan `main.tf`.

   Gebruik de [documentatie van azurerm_container_app_environment](https://registry.terraform.io/providers/hashicorp/azurerm/4.81.0/docs/resources/container_app_environment).

2. Zorg ervoor dat je Environment voldoet aan de volgende eisen:

   - Een unieke, herkenbare naam die verschilt van je bestaande dotNOVI-resources.
   - Je bestaande Resource Group, waarnaar je verwijst via de data source uit challenge 1.
   - North Europe als regio, waarbij je gebruikmaakt van `var.location`. Gebruik je een eigen Azure-account, dan mag je indien nodig een andere beschikbare regio kiezen zoals beschreven in challenge 1.
   - Consumption-hosting.\*
   - Geen afzonderlijke Log Analytics-workspace.\*

   \* Gebruik voor deze twee eisen onderstaande configuratie binnen de resource:

   ```hcl
   logs_destination = ""

   workload_profile {
     name                  = "Consumption"
     workload_profile_type = "Consumption"
   }
   ```

### Container App

3. Voeg een resource van het type `azurerm_container_app` toe aan `main.tf`.

   Gebruik de [documentatie van azurerm_container_app](https://registry.terraform.io/providers/hashicorp/azurerm/4.81.0/docs/resources/container_app).

4. Zorg ervoor dat je Container App voldoet aan de volgende eisen:

   | Eigenschap | Waarde |
   |---|---|
   | Container-image | `docker.io/library/nginx:alpine` |
   | Revision mode | Single |
   | Workload profile | Consumption |
   | CPU | 0.25 vCPU |
   | Geheugen | 0.5Gi |
   | Minimum replicas | 0 |
   | Maximum replicas | 1 |
   | Aantal containers | 1 |
   | External ingress | Ingeschakeld |
   | Target port | 80 |
   | Verkeer naar laatste revision | 100% |
   | Tag | environment = development |

5. Verwijs vanuit je Container App naar de Container Apps Environment die je in dezelfde Terraform-configuratie beschrijft. Gebruik hiervoor een verwijzing naar de resource in plaats van een hardcoded ID. Tijdens de docentdemonstratie heb je gezien hoe je naar eigenschappen van een resource of data source verwijst. Bekijk voor deze toepassing de **Example Usage** van de [Container App-resource](https://registry.terraform.io/providers/hashicorp/azurerm/4.81.0/docs/resources/container_app) en let op het argument `container_app_environment_id`. Lees indien nodig de [Terraform-documentatie over verwijzingen naar resources](https://developer.hashicorp.com/terraform/language/expressions/references#references-to-resource-attributes).

6. Voeg een output toe waarmee Terraform de HTTPS-URL van je Container App toont. Zoek in de documentatie van de Container App op welke eigenschap hiervoor beschikbaar is.

   Gebruik indien nodig de [Terraform-documentatie over output values](https://developer.hashicorp.com/terraform/language/values/outputs).

**Vraag:** Hoe weet Terraform welke van de twee resources als eerste aangemaakt moet worden?

## Challenge 3 – Realiseer je infrastructuur

1. Controleer je configuratie:

   ```powershell
   terraform fmt
   terraform validate
   terraform plan
   ```

2. Bestudeer de plan-output voordat je verdergaat. Beantwoord de volgende vragen:

   - Hoeveel resources worden aangemaakt?
   - Wordt je bestaande Resource Group aangepast?
   - Welke waarden zijn pas bekend nadat de infrastructuur is aangemaakt?

3. Wanneer het plan klopt, voer je de wijzigingen uit:

   ```powershell
   terraform apply
   ```

   Controleer het plan opnieuw en bevestig met `yes`.

   **Let op:** het aanmaken van een Container Apps Environment duurt doorgaans enkele minuten, maar kan ook 20 minuten of langer duren. Duurt het langer dan 20 minuten, controleer dan in de Azure Portal of de Environment nog wordt aangemaakt en overleg zo nodig met de docent. Gebruik de wachttijd om je configuratie nog eens door te nemen. Start geen tweede Terraform-operatie binnen hetzelfde project.

4. Ga na afloop naar de [Azure Portal](https://portal.azure.com) en open via **Resource groups** je eigen Resource Group. Bekijk het overzicht van de resources. Je nieuwe Container Apps Environment en Container App moeten hier tussen staan met de namen die je in `main.tf` hebt opgegeven. Open beide resources en controleer of de provisioning is geslaagd (bijvoorbeeld via de provisioningstatus of de Activity log). Controleer ook of je bestaande dotNOVI-resources nog aanwezig zijn.

5. Open de HTTPS-URL uit de Terraform-output en controleer of je de NGINX-welkomstpagina ziet.

6. Bekijk welke resources in de Terraform state zijn opgenomen:

   ```powershell
   terraform state list
   ```

**Vraag:** Waarom houdt Terraform bij welke resources het beheert?

## Challenge 4 – Wijzig je infrastructuur

1. Voer opnieuw een plan uit zonder je configuratie te wijzigen:

   ```powershell
   terraform plan
   ```

   **Vraag:** Waarom zou Terraform nu geen wijzigingen moeten voorstellen?

2. Wijzig in `main.tf` de environment-tag van je Container App van `development` naar `production`.

3. Voorspel wat er gaat gebeuren:

   - Wordt de Container App aangepast of opnieuw aangemaakt?
   - Verandert er iets aan de Container Apps Environment?

4. Controleer je voorspelling:

   ```powershell
   terraform plan
   ```

5. Voer de wijziging door:

   ```powershell
   terraform apply
   ```

6. Controleer in de Azure Portal of de tag daadwerkelijk is gewijzigd en of de NGINX-welkomstpagina nog bereikbaar is.

## Challenge 5 – Ruim je infrastructuur op

**Kosten:** gebruik je een eigen Azure-account, dan ben je zelf verantwoordelijk voor de kosten en het bewaken van je eventuele Azure-tegoed. Ook Cloud Shell-opslag kan kosten met zich meebrengen. De Consumption-configuratie met maximaal één replica beperkt het resourcegebruik, maar garandeert niet dat alles gratis is. Verwijder daarom de oefenresources zoals hieronder beschreven. Behoud je bestaande dotNOVI-infrastructuur en Cloud Shell-opslag.

**Let op:** het verwijderen van de infrastructuur kan enkele minuten tot ruim 22 minuten duren. Start deze challenge aan het einde van de praktijktijd. Je kunt `terraform destroy` tijdens de gezamenlijke bespreking laten doorlopen. Is het verwijderen aan het einde van de les nog niet afgerond, rond het dan direct na de les af. Houd Cloud Shell open en controleer het resultaat. Wordt de operatie onderbroken, volg dan de instructies bij [Onderbroken Terraform-operatie](#onderbroken-terraform-operatie). Rond het opruimen dezelfde dag af om onnodige kosten te voorkomen.

1. Controleer welke resources Terraform gaat verwijderen:

   ```powershell
   terraform plan -destroy
   ```

   Controleer zorgvuldig of uitsluitend de twee resources van deze opdracht worden verwijderd.

2. Verwijder de infrastructuur:

   ```powershell
   terraform destroy
   ```

   Controleer het plan opnieuw en bevestig met `yes`.

3. Wacht tot Terraform aangeeft dat het verwijderen is afgerond.

4. Ga in de [Azure Portal](https://portal.azure.com) naar **Resource groups** en open je eigen Resource Group. Vernieuw indien nodig het overzicht van de resources en controleer of:

   - De Container App die je voor deze opdracht hebt aangemaakt niet meer in de lijst met resources staat.
   - De Container Apps Environment die je voor deze opdracht hebt aangemaakt niet meer in de lijst met resources staat.
   - Je bestaande Resource Group en overige resources, waaronder je dotNOVI-deployment, nog aanwezig zijn.

5. Controleer de Terraform state:

   ```powershell
   terraform state list
   ```

   Er mogen geen door Terraform beheerde resources van deze opdracht meer in de state staan.

**Vraag:** Waarom is het belangrijk om de Terraform state te bewaren totdat alle beheerde infrastructuur is opgeruimd?

## Troubleshooting

| Probleem | Controleer |
|---|---|
| Terraform loopt vast | Werk je rechtstreeks vanuit `$HOME/clouddrive`? |
| AuthorizationFailed | Gebruik je de juiste subscription en Resource Group? |
| MissingSubscriptionRegistration | Eigen Azure-account: registreer de ontbrekende resource provider zoals beschreven in challenge 1. Azure Labs: overleg met de docent. |
| RequestDisallowedByPolicy | Voldoet je configuratie aan alle genoemde eisen? |
| Applicatie niet bereikbaar | Controleer ingress, target port en de status van de Container App. |
| Cloud Shell-sessie onderbroken | Open Cloud Shell opnieuw en navigeer terug naar je projectdirectory. |
| Onderbroken Terraform-operatie | Volg de stappen bij [Onderbroken Terraform-operatie](#onderbroken-terraform-operatie) hieronder. |

### Onderbroken Terraform-operatie

Wanneer je Cloud Shell-sessie tijdens een `terraform apply` of `terraform destroy` wordt onderbroken, betekent dit niet automatisch dat Azure ook is gestopt met het aanmaken of verwijderen van resources.

Controleer daarom het volgende voordat je verdergaat:

1. **Azure Portal:** welke resources van je opdracht bestaan er? Zijn ze succesvol aangemaakt, worden ze nog aangemaakt of verwijderd, of is er een fout opgetreden?
2. **Terraform state (`terraform state list`):** welke resources heeft Terraform geregistreerd in de state? Vergelijk deze met de resources in de Azure Portal.
3. **Terraform plan (`terraform plan`):** welke wijzigingen wil Terraform nog uitvoeren? Komen deze overeen met wat je verwacht? Gebruik `terraform plan -destroy` wanneer je bezig was met opruimen.

Wacht totdat eventuele lopende Azure-operaties zijn afgerond voordat je verdergaat.

Bestaat een resource wel in Azure, maar staat deze niet in de Terraform state? Krijg je een state-lockfout of zie je onverwachte wijzigingen in het plan? Overleg dan eerst met de docent voordat je opnieuw apply of destroy uitvoert.

Verwijder nooit zomaar je state-bestand.

## Hints – Werken met bestanden in Cloud Shell

Hieronder staan enkele algemene commando's die je kunt gebruiken om bestanden en directories aan te maken, te bekijken en te bewerken vanuit PowerShell.

| Commando | Functie |
|---|---|
| `Get-Location` | Huidige directory tonen |
| `Get-ChildItem -Force` | Bestanden en directories tonen, inclusief verborgen bestanden |
| `New-Item -ItemType Directory -Path voorbeeld` | Directory aanmaken |
| `Set-Location voorbeeld` | Naar een directory navigeren |
| `New-Item -ItemType File -Path voorbeeld.txt` | Leeg bestand aanmaken |
| `code voorbeeld.txt` | Bestand openen in de Cloud Shell-editor |
| `code .` | Huidige directory openen in de Cloud Shell-editor |
| `Get-Content voorbeeld.txt` | Inhoud van een bestand tonen |

### Een bestand bewerken

Open een bestaand bestand met:

```powershell
code voorbeeld.txt
```

Voeg tekst of code toe in de editor en sla het bestand op met `Ctrl + S`.

Je kunt ook rechtstreeks vanuit PowerShell tekst naar een bestand schrijven:

```powershell
Set-Content -Path voorbeeld.txt -Value "Hello World"
```

Let op: `Set-Content` overschrijft de bestaande inhoud van een bestand.

Meer informatie: [Microsoft Learn – Azure Cloud Shell-editor](https://learn.microsoft.com/en-us/azure/cloud-shell/use-cloud-shell-editor-new).

