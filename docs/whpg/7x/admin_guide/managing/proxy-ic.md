---
title: Configuring Proxies for the WarehousePG Interconnect

---

You can configure a WarehousePG cluster to use proxies for interconnect communication to reduce the use of connections and ports during query processing.

The WarehousePG *interconnect* (the networking layer) refers to the inter-process communication between segments and the network infrastructure on which this communication relies. For information about the WarehousePG architecture and interconnect, see [About the WarehousePG Architecture](../intro/arch_overview.md).

In general, when running a query, a QD (query dispatcher) on the WarehousePG coordinator creates connections to one or more QE (query executor) processes on segments, and a QE can create connections to other QEs. For a description of WarehousePG query processing and parallel query processing, see [About WarehousePG Query Processing](../query/parallel-proc.md).

By default, connections between the QD on the coordinator and QEs on segment instances and between QEs on different segment instances require a separate network port. You can configure a WarehousePG cluster to use proxies when WarehousePG communicates between the QD and QEs and between QEs on different segment instances. The interconnect proxies require only one network connection for WarehousePG internal communication between two segment instances, so it consumes fewer connections and ports than `TCP` mode, and has better performance than `UDPIFC` mode in a high-latency network.

To enable interconnect proxies for the WarehousePG cluster, set these system configuration parameters.

-   List the proxy ports with the parameter [gp_interconnect_proxy_addresses](../../ref_guide/config_params/guc-list.md#gp_interconnect_proxy_addresses). You must specify a proxy port for the coordinator, standby coordinator, and all segment instances. `gpinitsystem` writes this parameter when the cluster configuration file sets `PROXY_PORT_BASE`, `COORDINATOR_PROXY_PORT`, `MIRROR_PROXY_PORT_BASE` (with mirrors) and `STANDBY_PROXY_PORT` (with a standby coordinator on the coordinator host).
-   Set the parameter [gp_interconnect_type](../../ref_guide/config_params/guc-list.md#gp_interconnect_type) to `proxy`.

Setting `gp_interconnect_proxy_addresses` starts the proxy processes of the coordinator and the primary segment instances, and they bind their ports even when `gp_interconnect_type` has another value. Queries use the proxies only when `gp_interconnect_type` is `proxy`.

::: info Note
`gpexpand` and `gpinitstandby` keep `gp_interconnect_proxy_addresses` up to date. `gpexpand` adds an entry for every new segment instance, derived from the existing entries of the same role, and `gpexpand -r` removes the entries of the segment instances that it rolls back. `gpinitstandby` adds or removes the entry of the standby coordinator and reloads the configuration. You don't need to deactivate interconnect proxies before expanding the cluster.
:::

`gpexpand` stops with an error when the existing segment instances of a role don't all keep the same offset between their data port and their proxy port, or when a derived proxy port is already used by another proxy or a postmaster on the same host. In that case, set the parameter yourself as described in [Setting the Interconnect Proxy Addresses](#set_proxy_address) and run `gpexpand` again.

When the standby coordinator runs on the coordinator host, use the `--standby-proxy-port` option of `gpinitstandby` to set its proxy port. Without the option, `gpinitstandby` reports the conflict and leaves the standby coordinator out of the interconnect proxies.

Only `gpinitsystem`, `gpexpand`, and `gpinitstandby` maintain `gp_interconnect_proxy_addresses`. Update it yourself, as described in [Setting the Interconnect Proxy Addresses](#set_proxy_address), in these cases:

-   After you run `gpaddmirrors`.
-   After `gpmovemirrors` or `gprecoverseg -p` moves an instance to another host.
-   Whenever the port of an instance changes.
-   After you run `gpactivatestandby`. The entry of the old coordinator stays in the value, so remove it.

Set the parameter with `gpconfig -c` and reload with `gpstop -u`. Don't use `ALTER SYSTEM`, because a value in `postgresql.auto.conf` overrides the one that the utilities write, and `gpexpand` and `gpinitstandby` stop when they find the parameter set that way.

**Parent topic:** [Managing a WarehousePG cluster](index.md)

<a id="topic_z4l_lcg_4mb"></a>

## Example

This example sets up a WarehousePG cluster to use proxies for the WarehousePG interconnect when running queries. The example sets the [gp_interconnect_proxy_addresses](../../ref_guide/config_params/guc-list.md#gp_interconnect_proxy_addresses) parameter and tests the proxies before setting the [gp_interconnect_type](../../ref_guide/config_params/guc-list.md#gp_interconnect_type) parameter for the WarehousePG cluster.

-   [Setting the Interconnect Proxy Addresses](#set_proxy_address)
-   [Testing the Interconnect Proxies](#test_proxy)
-   [Setting Interconnect Proxies for the System](#set_gpdb_proxy)

<a id="set_proxy_address"></a>

### Setting the Interconnect Proxy Addresses

If `gpinitsystem` did not write the `gp_interconnect_proxy_addresses` parameter, set it to specify the proxy ports for the coordinator and segment instances. The syntax for the value has the following format. The value is validated when it is set. Every entry must have the four fields, and no dbid or host and port may be listed twice.

```
<db_id>:<cont_id>:<seg_address>:<port>[, ... ]
```

For the coordinator, standby coordinator, and segment instance, the first three fields, db_id, cont_id, and seg_address can be found in the [gp_segment_configuration](../../ref_guide/system_catalogs/system_catalogs_definitions/gp_segment_configuration.md) catalog table. The fourth field, port, is the proxy port for the WarehousePG coordinator or a segment instance.

-   db_id is the `dbid` column in the catalog table.
-   cont_id is the `content` column in the catalog table.
-   seg_address is the IP address or hostname corresponding to the `address` column in the catalog table.
-   port is the TCP/IP port for the segment instance proxy that you specify.

> **Important** If a segment instance hostname is bound to a different IP address at runtime, you must run `gpstop -u` to re-load the `gp_interconnect_proxy_addresses` value.

This is an example PL/Python function that displays or sets the segment instance proxy port values for the `gp_interconnect_proxy_addresses` parameter. To create and run the function, you must enable PL/Python in the database with the `CREATE EXTENSION plpython3u` command.

```
--
-- A PL/Python function to setup the interconnect proxy addresses.
-- Requires the Python modules os and socket.
--
-- Usage:
--   select my_setup_ic_proxy(-1000, '');              -- display IC proxy values for segments
--   select my_setup_ic_proxy(-1000, 'update proxy');  -- update the gp_interconnect_proxy_addresses parameter
--
-- The first argument, "delta", is used to calculate the proxy port with this formula:
--
--   proxy_port = postmaster_port + delta
--
-- The second argument, "action", is used to update the gp_interconnect_proxy_addresses parameter.
-- The parameter is not updated unless "action" is 'update proxy'.
-- Note that running  "gpstop -u" is required for the update to take effect. 
-- A WarehousePG cluster restart will also work.
--
create or replace function my_setup_ic_proxy(delta int, action text)
returns table(dbid smallint, content smallint, address text, port int) as $$
    import os
    import socket

    results = []
    value = ''

    segs = plpy.execute('''SELECT dbid, content, port, address
                              FROM gp_segment_configuration
                            ORDER BY 1''')
    for seg in segs:
        dbid = seg['dbid']
        content = seg['content']
        port = seg['port']
        address = seg['address']

        # decide the proxy port
        port = port + delta

        # append to the result list
        results.append((dbid, content, address, port))

        # build the value for the GUC
        if value:
            value += ','
        value += '{}:{}:{}:{}'.format(dbid, content, address, port)

    if action.lower() == 'update proxy':
        os.system('''gpconfig -c gp_interconnect_proxy_addresses -v "{}"'''.format(value))
        plpy.notice('''the settings are applied, please reload with 'gpstop -u' to take effect.''')
    else:
        plpy.notice('''if the settings are correct, re-run with 'update proxy' to apply.''')
    return results
$$ language plpython3u execute on coordinator;
```

> **Note** When you run the function, you should connect to the database using the WarehousePG interconnect type `UDPIFC` or `TCP`. This example uses `psql` to connect to the database `mytest` with the interconnect type `UDPIFC`.

```
PGOPTIONS="-c gp_interconnect_type=udpifc" psql -d mytest
```

Running this command lists the segment instance values for the `gp_interconnect_proxy_addresses` parameter.

```
select my_setup_ic_proxy(-1000, '');
```

This command runs the function to set the parameter.

```
select my_setup_ic_proxy(-1000, 'update proxy');
```

As an alternative, you can run the [gpconfig](../../ref_guide/utility_guide/reference/gpconfig.md) utility to set the `gp_interconnect_proxy_addresses` parameter. The example WarehousePG cluster consists of a coordinator and a single segment instance.

```
gpconfig -c gp_interconnect_proxy_addresses -v "1:-1:192.168.180.50:35432,2:0:192.168.180.54:35000"
```

After setting the `gp_interconnect_proxy_addresses` parameter, reload the `postgresql.conf` file with the `gpstop -u` command. This command does not stop and restart the WarehousePG cluster.

<a id="test_proxy"></a>

### Testing the Interconnect Proxies

To test the proxy ports configured for the system, you can set the `PGOPTIONS` environment variable when you start a `psql` session in a command shell. This command sets the environment variable to enable interconnect proxies, starts `psql`, and logs into the database `mytest`.

```
PGOPTIONS="-c gp_interconnect_type=proxy" psql -d mytest
```

You can run queries in the shell to test the system. For example, you can run a query that accesses all the primary segment instances. This query displays the segment IDs and number of rows on the segment instance from the table `sales`.

```
# SELECT gp_segment_id, COUNT(*) FROM sales GROUP BY gp_segment_id ;
```

<a id="set_gpdb_proxy"></a>

### Setting Interconnect Proxies for the System

After you have tested the interconnect proxies for the system, set the server configuration parameter for the system with the `gpconfig` utility.

```
gpconfig -c  gp_interconnect_type -v proxy
```

Reload the `postgresql.conf` file with the `gpstop -u` command. This command does not stop and restart the WarehousePG cluster.

<a id="proxy_tls"></a>

## Encrypting the Proxy Connections with TLS

You can encrypt the connections between the interconnect proxies of different instances with TLS 1.3. The connection between a query process and the proxy of its own instance stays on the host and isn't encrypted.

::: info Version availability
Encrypting the proxy connections with TLS is available starting with WarehousePG 7.7.0.
:::

To turn encryption on, set [whpg_interconnect_proxy_tls_enable](../../ref_guide/config_params/guc-list.md#whpg_interconnect_proxy_tls_enable) and restart the cluster.

```
gpconfig -c whpg_interconnect_proxy_tls_enable -v on
gpstop -ar
```

The setting applies to the whole cluster. A proxy that uses TLS and a proxy that does not cannot connect to each other, so the parameter must have the same value on the coordinator, the standby coordinator and every segment instance, and all of them must be restarted together. When the values differ, the proxy that uses TLS logs the failed connection attempts with a hint to check the setting on the other instance.

There are three levels of protection, depending on which of the other parameters are set.

-   **Encryption only.** With only `whpg_interconnect_proxy_tls_enable` set, each proxy generates a self-signed certificate when it starts. The traffic is encrypted, but a proxy does not verify which proxy it is connected to.
-   **A configured certificate.** Set [whpg_interconnect_proxy_tls_cert_file](../../ref_guide/config_params/guc-list.md#whpg_interconnect_proxy_tls_cert_file) and [whpg_interconnect_proxy_tls_key_file](../../ref_guide/config_params/guc-list.md#whpg_interconnect_proxy_tls_key_file) to make the proxy present a certificate of your own. The two parameters must be set together. The certificate file may contain the intermediate CA certificates after the certificate itself. The key file must not be readable by the group or by other users, and the key must not be protected by a passphrase.
-   **Mutual verification.** In addition, set [whpg_interconnect_proxy_tls_ca_file](../../ref_guide/config_params/guc-list.md#whpg_interconnect_proxy_tls_ca_file) to a file with the CA certificates. Both ends of every connection then require a certificate that was issued by one of these CAs and refuse a proxy that cannot present one. This is the only level that keeps a host without a certificate from joining the interconnect.

The files must exist on every host, at the path the parameter names. This example configures mutual verification.

```
gpconfig -c whpg_interconnect_proxy_tls_cert_file -v /etc/whpg/tls/ic-proxy.crt
gpconfig -c whpg_interconnect_proxy_tls_key_file -v /etc/whpg/tls/ic-proxy.key
gpconfig -c whpg_interconnect_proxy_tls_ca_file -v /etc/whpg/tls/ca.crt
gpstop -u
```

Mutual verification checks only that the certificate was issued by one of the configured CAs. The certificate is not matched against the host name or the instance, so a certificate issued by the CA is accepted from any proxy, and no certificate revocation list is consulted. Use a CA that issues certificates for this cluster only.

### Renewing Certificates

The certificate, key and CA files are read again each time the configuration is reloaded with `gpstop -u`, also when the parameters still name the same paths. To renew a certificate, replace the files on every host and reload. No restart is needed. New connections use the new files, and connections that are already established stay as they are.

To replace the CA without an interruption, reload in three steps:

1.  Install a CA file that contains both the old and the new CA certificates.
2.  Install the certificates and keys issued by the new CA.
3.  Install a CA file that contains only the new CA certificate.

If the files cannot be used after a reload, for example because the key does not match the certificate, the proxy logs the error and keeps using the previous ones. If they cannot be used when an instance starts, there are no previous ones to keep. The proxy of that instance logs the error and doesn't serve, and queries that use interconnect proxies on that instance fail with the reason. Correct the files and reload with `gpstop -u`.

### Limitations

-   The protocol version and the cipher suite are fixed: TLS 1.3 with `TLS_AES_256_GCM_SHA384`.
-   Encryption runs in the proxy processes and makes them use more CPU. Query run times are not affected as long as the proxies are not the bottleneck.
-   TLS does not make the proxy ports safe to expose outside the cluster network. Anyone who can reach a proxy port can make the proxy spend CPU on TLS handshakes. Keep the ports reachable from the cluster hosts only.
