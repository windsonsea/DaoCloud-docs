# DaoCloud Product Security Whitepaper

DaoCloud Product is a computational scheduling and AI open ecosystem platform built on the Kubernetes (K8s) container platform. To enhance platform security, DaoCloud Product provides a range of security mechanisms; whether and how these mechanisms take effect depends on the deployment environment and operations configuration. This whitepaper introduces the platform's security architecture and related measures.

## Platform Security Architecture

DaoCloud Product adopts a containerized microservice architecture, with application orchestration and management based on Kubernetes. The platform’s security architecture mainly consists of the following parts:

- **Identity Authentication and Access Control**: OAuth2.0 and Role-Based Access Control (RBAC) are used for permission management to restrict access to relevant resources to authorized users.
- **Data Encryption**: Stored data can be encrypted using AES-256, and data in transit can be encrypted using TLS (such as TLS 1.3); the algorithms and protocol versions actually enabled depend on the deployment configuration and are used to reduce the risk of data leakage and tampering.
- **Logs and Monitoring**: OpenTelemetry is integrated for logging, and Prometheus and Grafana are used for monitoring; the logging scope, retention period, and monitoring configuration depend on the deployment environment and support security event traceability.
- **Container Security**: Kubernetes admission controls (such as Pod Security Admission) and Pod security contexts can be used to restrict container permissions, image signing helps ensure trusted image sources, and runtime security policies reduce the risk of malicious code execution; the relevant policies must be configured and enabled in the cluster as needed.
- **Network Security**: A zero-trust network architecture based on Istio supports secure communication between microservices, and CNI plugins can be used to strengthen container network isolation; actual capabilities depend on the deployment configuration.
- **Model Security**: DaoCloud Product provides security mechanisms to help improve model integrity and trustworthiness, especially for large AI models; actual effects depend on the deployment configuration and usage.

## Identity and Access Control

DaoCloud Product supports a multi-layer identity authentication mechanism to enhance the security of user authentication (how it is enabled depends on the deployment configuration):

- **OAuth2.0 + OIDC** for Single Sign-On (SSO) authentication, allowing users to access multiple integrated services and reducing repeated entry of credentials; availability depends on the deployment configuration.
- **Role-Based Access Control (RBAC)**, allowing administrators to define permissions for different roles to restrict access to resources relevant to their responsibilities.
- **Multi-Factor Authentication (MFA)**, which can be configured to require users to provide additional identity verification (such as SMS codes or hardware tokens) to enhance account security.
- **API Access Key Management**, providing short-term tokens and fine-grained permission control to limit API access and reduce the risk of unauthorized calls.

## Data Encryption

- **Transmission Encryption**: API communications can be encrypted using TLS (such as TLS 1.3). The protocol version actually negotiated depends on the TLS configuration of the ingress gateway and components (for example, the gateway's ssl_protocols parameter); restrict the allowed TLS versions during deployment according to your security requirements to reduce the risk of interception or tampering in transit.
- **Storage Encryption**: Stored data can be encrypted with AES-256 to reduce the risk of data access if disks are stolen or lost; the encryption scope and key management depend on the deployment configuration.
- **Key Management**: Supports the use of Kubernetes Secrets and HashiCorp Vault for key management, with keys rotated periodically and key access restricted as configured.

## Data Backup and Recovery

- **Data Backup**: The container management module supports application backup and etcd backup. After velero is deployed and backup storage is configured, backups can be run manually or on a schedule defined in a backup plan; backup frequency, retention period, and storage location are configured by the deployment operator or user.
- **Disaster Recovery (DR) Plan**: Application backups can be restored to the same or a different cluster, while etcd backups can only be restored to the original cluster. Offsite disaster recovery and automatic failover require the deployment operator to plan and configure accordingly, including backup storage, cluster high availability, and DR measures.
- **Data Integrity Checks**: Hash algorithms can be used for periodic data integrity verification to help detect tampering or corruption.

## Network Security

DaoCloud Product provides zero-trust security architecture capabilities to enhance platform network security (actual enablement depends on the deployment configuration):

- **East-West Traffic Security**: Supports mTLS (mutual TLS) through Istio Service Mesh to encrypt communication between microservices, and provides traffic control, authentication, and authorization as configured.
- **North-South Traffic Security**: A Web Application Firewall (WAF) can be deployed to filter malicious traffic and help reduce the risk of common attacks such as SQL injection and XSS.
- **DDoS Protection**: Kubernetes Ingress provides routing only and does not itself provide DDoS detection or traffic scrubbing. If such protection is required, the deployer must configure a CDN or dedicated protection service with these capabilities for traffic cleaning and DDoS detection and mitigation.
- **Firewall Policies**: Kubernetes Network Policy rules can be used to restrict access between Pods based on the principle of least privilege (must be configured and enabled in the cluster).

## Container and Compute Security

DaoCloud Product provides multiple security mechanisms at the container level to enhance compute security (depending on deployment and configuration):

- **Image Security**: Trivy can be used to scan container images for vulnerabilities. Whether scanning is enabled (for example, through registry scan plugins), the scanning scope, and remediation of known vulnerabilities are the responsibility of the deployer and depend on the deployment configuration and the deployer's security process.
- **Pod Security Configuration**: Pod security contexts and admission controls can be used to restrict privileged containers and avoid running services as root; the relevant policies must be configured and enabled in the cluster to reduce the risk of attack.
- **Sandbox Runtime**: gVisor and Kata Containers are supported to add an additional layer of security between containers and hosts.
- **Real-time Threat Detection**: Falco requires separate deployment and configuration by the operator; once deployed, it can be used to monitor container runtime behavior and detect abnormal access, malicious processes, and suspicious network traffic according to rules.

## Large Model Security

For AI large model applications, DaoCloud Product provides the following security mechanisms (subject to deployment configuration):

- **Model Integrity Protection**: Model files can be protected with signatures and hash checks to help identify whether they have been tampered with.
- **Model Access Control**: RBAC and API access tokens can be used to restrict calls to models and reduce the risk of unauthorized access.
- **Inference Security**: AI inference tasks can be executed in sandbox environments to reduce the risk of malicious code running during inference.
- **Data Privacy Protection**: Access controls, data isolation, and privacy protection technologies enabled according to the deployment configuration can be used to reduce the risk of AI training data leakage.
- **Adversarial Attack Protection**: Detection and mitigation of adversarial sample attacks can be enabled as configured to reduce the risk of erroneous model inference caused by malicious inputs.

## Monitoring and Auditing

- **Log Collection**: OpenTelemetry is integrated to log API calls, user actions, and system events; the logging scope and retention period depend on the deployment configuration.
- **Security Event Monitoring**: SIEM (Security Information and Event Management) or similar tools can be integrated to analyze logs, detect potential security threats according to rules, and generate alerts.
- **Anomaly Detection**: Rule-based or other detection capabilities can be used to identify abnormal behaviors such as unusual logins, privilege escalations, or malicious code execution, and respond according to configuration.
- **Operational Audits**: User actions can be logged to provide audit logs; the specific scope and retention period depend on the deployment configuration and support compliance auditing.

## Security Certification

Shanghai DaoCloud Technology Co., Ltd. has obtained ISO/IEC 27001:2022 Information Security Management System certification, with the certification scope subject to the valid certificate; this certification does not constitute a guarantee of the security of any specific product function or deployment environment.

DaoCloud Product provides security mechanisms in accordance with applicable law and industry practice to enhance security in scenarios such as compute scheduling, model access and management, and AI application development and management; actual effects depend on the deployment configuration and operations management. We will continue to improve security mechanisms to address evolving security threats.
