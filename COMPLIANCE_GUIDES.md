# Compliance Guides

## GDPR Compliance

### What is GDPR?
General Data Protection Regulation (GDPR) is a European Union law that governs data protection and privacy.

### Key Requirements

#### 1. Data Minimization
```typescript
// Collect only necessary data
interface UserInput {
  email: string;      // Required for account
  name: string;       // Required for identification
  // Don't collect: phone, address, etc. unless needed
}
```

#### 2. Consent Management
```typescript
// Consent tracking
interface Consent {
  userId: string;
  type: 'marketing' | 'analytics' | 'third_party';
  granted: boolean;
  timestamp: Date;
  ipAddress: string;
}

// Consent API
app.post('/consent', async (req, res) => {
  const { type, granted } = req.body;
  await db.consent.create({
    data: {
      userId: req.user.id,
      type,
      granted,
      timestamp: new Date(),
      ipAddress: req.ip,
    },
  });
});
```

#### 3. Right to Erasure (Right to be Forgotten)
```typescript
// Delete user data
app.delete('/user/data', async (req, res) => {
  const userId = req.user.id;
  
  // Delete all user data
  await db.user.delete({ where: { id: userId } });
  await db.post.deleteMany({ where: { authorId: userId } });
  await db.comment.deleteMany({ where: { authorId: userId } });
  
  // Log deletion
  await logDeletion(userId, req.ip);
  
  return { success: true };
});
```

#### 4. Data Portability
```typescript
// Export user data
app.get('/user/export', async (req, res) => {
  const userId = req.user.id;
  
  const data = {
    profile: await db.user.findUnique({ where: { id: userId } }),
    posts: await db.post.findMany({ where: { authorId: userId } }),
    comments: await db.comment.findMany({ where: { authorId: userId } }),
  };
  
  res.setHeader('Content-Type', 'application/json');
  res.setHeader('Content-Disposition', 'attachment; filename=user-data.json');
  return res.json(data);
});
```

#### 5. Privacy by Design
```typescript
// Encrypt sensitive data
import crypto from 'crypto';

const ALGORITHM = 'aes-256-gcm';

function encrypt(text: string, secret: string): string {
  const key = crypto.scryptSync(secret, 'salt', 32);
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv(ALGORITHM, key, iv);
  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  const authTag = cipher.getAuthTag();
  return `${iv.toString('hex')}:${authTag.toString('hex')}:${encrypted}`;
}
```

### GDPR Checklist

- [ ] Privacy policy published
- [ ] Consent mechanism implemented
- [ ] Data minimization applied
- [ ] Right to erasure implemented
- [ ] Data portability implemented
- [ ] Data protection officer assigned (if required)
- [ ] Data breach notification process defined
- [ ] Privacy impact assessment completed

---

## HIPAA Compliance

### What is HIPAA?
Health Insurance Portability and Accountability Act (HIPAA) is a US law that protects sensitive patient health information.

### Key Requirements

#### 1. Administrative Safeguards
```yaml
# Security management process
security_management:
  - risk_analysis: annual
  - risk_management: ongoing
  - information_system_activity_review: monthly
  - security_incident_procedures: documented
  - contingency_plan: tested annually
```

#### 2. Physical Safeguards
```yaml
# Facility access controls
facility_access:
  - contingency_operations: defined
  - facility_security_plan: documented
  - access_control: implemented
  - validation_procedures: in_place
  - maintenance_records: maintained
```

#### 3. Technical Safeguards
```typescript
// Access control
interface AccessControl {
  userId: string;
  role: 'admin' | 'doctor' | 'nurse' | 'patient';
  permissions: string[];
  lastAccess: Date;
}

// Audit logging
interface AuditLog {
  userId: string;
  action: 'read' | 'write' | 'delete';
  resource: string;
  timestamp: Date;
  ipAddress: string;
  userAgent: string;
}

// Encryption
const encryptionConfig = {
  algorithm: 'aes-256-gcm',
  keyRotation: '90 days',
  atRest: true,
  inTransit: true,
};
```

#### 4. Breach Notification
```typescript
// Breach notification process
async function notifyBreach(incident: Incident) {
  // 1. Document the breach
  await documentBreach(incident);
  
  // 2. Notify affected individuals
  await notifyIndividuals(incident.affectedUsers);
  
  // 3. Notify HHS (if required)
  if (incident.affectedUsers > 500) {
    await notifyHHS(incident);
  }
  
  // 4. Notify media (if required)
  if (incident.affectedUsers > 500) {
    await notifyMedia(incident);
  }
}
```

### HIPAA Checklist

- [ ] Privacy officer appointed
- [ ] Security officer appointed
- [ ] Risk analysis completed
- [ ] Workforce training completed
- [ ] Access controls implemented
- [ ] Audit logging implemented
- [ ] Encryption implemented
- [ ] Breach notification process defined
- [ ] Business associate agreements in place

---

## SOC 2 Compliance

### What is SOC 2?
Service Organization Control 2 (SOC 2) is a framework for managing customer data based on five trust service criteria.

### Trust Service Criteria

#### 1. Security
```typescript
// Security controls
const securityControls = {
  firewall: true,
  intrusionDetection: true,
  multiFactorAuth: true,
  encryptionAtRest: true,
  encryptionInTransit: true,
  accessControls: true,
  auditLogging: true,
};
```

#### 2. Availability
```typescript
// Availability controls
const availabilityControls = {
  uptime: '99.9%',
  disasterRecovery: true,
  backupStrategy: 'daily',
  failoverMechanism: true,
  monitoring: true,
  alerting: true,
};
```

#### 3. Processing Integrity
```typescript
// Processing integrity controls
const processingControls = {
  inputValidation: true,
  errorHandling: true,
  dataQualityChecks: true,
  processingMonitoring: true,
  auditTrail: true,
};
```

#### 4. Confidentiality
```typescript
// Confidentiality controls
const confidentialityControls = {
  dataClassification: true,
  accessControls: true,
  encryption: true,
  keyManagement: true,
  dataRetention: true,
  secureDeletion: true,
};
```

#### 5. Privacy
```typescript
// Privacy controls
const privacyControls = {
  privacyPolicy: true,
  consentManagement: true,
  dataMinimization: true,
  purposeLimitation: true,
  dataSubjectRights: true,
  crossBorderTransfer: true,
};
```

### SOC 2 Checklist

- [ ] Security controls implemented
- [ ] Availability controls implemented
- [ ] Processing integrity controls implemented
- [ ] Confidentiality controls implemented
- [ ] Privacy controls implemented
- [ ] Risk assessment completed
- [ ] Policies and procedures documented
- [ ] Monitoring and logging implemented
- [ ] Incident response plan defined
- [ ] Third-party audit completed

---

## PCI DSS Compliance

### What is PCI DSS?
Payment Card Industry Data Security Standard (PCI DSS) is a set of security standards for organizations that handle credit card data.

### Key Requirements

#### 1. Network Security
```yaml
# Firewall configuration
firewall:
  - inbound_rules: documented
  - outbound_rules: documented
  - deny_all_default: true
  - regular_reviews: quarterly
```

#### 2. Data Protection
```typescript
// Card data handling
const cardDataRules = {
  storage: 'Never store CVV',
  transmission: 'TLS 1.2+',
  encryption: 'AES-256',
  masking: 'Show only last 4 digits',
  retention: 'Minimum necessary',
};
```

#### 3. Access Control
```typescript
// Access control measures
const accessControl = {
  needToKnow: true,
  leastPrivilege: true,
  uniqueIds: true,
  multiFactorAuth: true,
  sessionTimeout: '15 minutes',
  auditLogging: true,
};
```

### PCI DSS Checklist

- [ ] Install and maintain firewall
- [ ] Change vendor defaults
- [ ] Protect stored cardholder data
- [ ] Encrypt transmission of cardholder data
- [ ] Use and update antivirus software
- [ ] Develop secure systems
- [ ] Restrict access by need-to-know
- [ ] Assign unique ID to each person
- [ ] Restrict physical access to cardholder data
- [ ] Track and monitor all access
- [ ] Regularly test security systems
- [ ] Maintain information security policy

---

## References

- GDPR Official Text
- HIPAA Official Text
- SOC 2 Trust Service Criteria
- PCI DSS Official Standards
