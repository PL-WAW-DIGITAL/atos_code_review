---
applyTo: "**/infinispan*.xml,**/infinispan*.yaml,**/infinispan*.yml,**/*datagrid*,**/*data-grid*,**/*cache*.xml,**/broker*.xml,**/artemis*,**/*amq*,**/*activemq*,**/*jms*.xml,**/login.config,**/*.cr.yaml"
---
# Red Hat Data Grid (Infinispan) and AMQ (Artemis / Streams) review

- Authentication/authorization: flag endpoints with security disabled (`<security-realm>` missing, `authentication` off on Hot Rod/REST/Memcached, anonymous `Infinispan`/`Artemis` access), default or documented credentials (`admin/admin`, `guest/guest`, `artemis/artemis`), and credentials in `infinispan.xml`, `broker.xml`, `artemis-users.properties`, `login.config`, or operator CRs (`Infinispan`/`ActiveMQArtemis` -> use `Secret` refs).
- Transport security: require TLS (and mTLS for inter-node/clients) on acceptors/connectors (`sslEnabled=true`, `needClientAuth`), JGroups encryption (`ASYM_ENCRYPT`), and no plaintext `tcp://` acceptors reachable outside the namespace; flag trust-all/`verifyHost=false`, outdated protocols, and `trustStorePassword` in plain text (use masked passwords/secrets).
- Deserialization: configure `<serialization><allow-list>` (or marshaller allow-list) with specific classes only; flag `JavaSerializationMarshaller`, wildcard `.*` allow-lists, and Artemis `ObjectMessage` with `deserialization allowlist/denylist` unset (`-Dorg.apache.activemq.artemis.jms.deserialization.allowlist`). Prefer JSON/Protobuf with schemas.
- Authorization: cache/queue ACLs and role mappings should be least privilege; flag `security-setting match="#"` granting `createAddress/send/consume/manage` to broad roles, wildcard addresses, `guest` access, and `admin` roles shared with applications.
- Management: Hawtio/Console/Jolokia, JMX (`-Dcom.sun.management.jmxremote` without auth/SSL), REST `/rest/v2`, Data Grid Console and Artemis web console (`bootstrap.xml` `bind="0.0.0.0"`) must not be internet/route exposed or unauthenticated; check Jolokia CORS `allow-origin`.
- Messaging logic: consumers must validate/size-limit payloads and handle poison messages (max redelivery, DLQ, no infinite retry that leaks data); do not execute message content; set `max-size`/`max-disk-usage`, address full policy, and connection limits to prevent DoS.
- Data protection: no PII/secrets in message bodies, headers, destination names, cache keys, or logs; use encryption/minimisation, TTL/expiry, and eviction for sensitive entries.
- Streams/Kafka (AMQ Streams): flag `PLAINTEXT` listeners, disabled ACL `authorization`, missing `KafkaUser` scoping, and `allow.everyone.if.no.acl.found=true`.
