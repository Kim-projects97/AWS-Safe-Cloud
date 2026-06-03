# CloudCorp – AWS Cloud Security Project

## Beskrivning

Detta projekt är en individuell uppgift inom kursen **Säkerhet i moln- och virtuella tjänster**. Uppgiften bygger på ett fiktivt scenario där företaget CloudCorp drabbats av ett dataintrång till följd av en osäker AWS-konfiguration.

Målet var att analysera incidenten, designa en ny säker molnarkitektur och implementera den med Infrastructure as Code (Terraform).

---

## Scenariot

CloudCorp är ett SaaS-företag som hanterar kunddata via en webbtjänst. Efter en migration till AWS utan tillräcklig säkerhetskompetens drabbades företaget av ett allvarligt dataintrång:

- En angripare hittade en **publik S3-bucket** och laddade ner all kunddata
- **Port 22 (SSH)** var öppen mot hela internet (0.0.0.0/0)
- **Ingen logging** fanns – intrånget gick oupptäckt
- **Ingen MFA**, ingen WAF, ingen Load Balancer

---

## Lösning

En ny säker AWS-arkitektur designades och implementerades med fokus på **Defense in Depth** – flera lager av skydd där varje komponent skyddar nästa.

### Arkitektur – Stockholm (eu-north-1)

```
Internet
    │
AWS Shield + CloudFront + WAF
    │
Route 53
    │
Internet Gateway
    │
Load Balancer (public subnet)
    │
Frontend EC2 – t3.small (private subnet)
    │
Backend EC2 – t3.medium (private subnet)
    │
RDS MySQL Multi-AZ (private DB subnet)
```

### DR-region – Frankfurt (eu-central-1)
- RDS Read Replica
- S3 Cross-Region Replication
- GDPR-compliant inom EU

---

## Säkerhetsprinciper

| Princip | Implementation |
|---|---|
| **Defense in Depth** | WAF → ALB → EC2 → RDS – flera skyddslager |
| **Least Privilege** | Separata IAM-roller per tjänst med minimala rättigheter |
| **Zero Trust** | Ingen direkt åtkomst – all trafik verifieras |
| **Separation of Duties** | InfraAdmins, BillingAdmins, SecurityAuditors, Developers |

---

## IAM-struktur

### Grupper
| Grupp | Syfte |
|---|---|
| InfraAdmins | Hanterar infrastruktur – ej fakturering |
| BillingAdmins | Hanterar kostnader – ej infrastruktur |
| SecurityAuditors | Läser loggar – kan ej ändra något |
| Developers | Deployer kod – begränsad EC2 via TBAC |

### Roller
| Roll | Syfte |
|---|---|
| EC2-Frontend-Role | Läsrättigheter till S3 /static/ |
| EC2-Backend-Role | S3 läsrättigheter + SSM Session Manager |
| CloudTrail-Role | Skriver loggar till S3 /logs/ |
| Log-Reader-Role | Temporär loggläsning via Assume Role (30 min) |
| Config-Role | AWS Config övervakning |
| S3-Replication-Role | Cross-Region Replication Stockholm → Frankfurt |

## Säkerhetsnoteringar

### Vad som skyddas:
- **S3** – Block Public Access, AES-256 kryptering, Versioning, Bucket Policy
- **EC2** – Inga publika IP-adresser, SSM istället för SSH (port 22 stängd)
- **RDS** – Privat DB-subnet utan internetroute, AES-256 kryptering
- **Nätverk** – Security Groups + NACLs för Defense in Depth
- **IAM** – Permission Boundary mot Privilege Escalation

## Lärdomar

- **Defense in Depth** är inte bara en princip – det är ett tankesätt som genomsyrar varje arkitekturval
- Balansen mellan säkerhet och kostnad är en av de svåraste utmaningarna i molnarkitektur
- IaC med Terraform eliminerar mänskliga konfigurationsmisstag och gör miljön reproducerbar
- SSM Session Manager är ett säkrare alternativ till SSH som eliminerar behovet av öppna portar
