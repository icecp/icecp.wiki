### Install


1. Follow the [installation guide](http://redmine.named-data.net/projects/application-development-documentation-guides/wiki/Step-By-Step_-_Common_Client_Libraries#Ubuntu-1204).
2. Verify it is working correctly:
  a. run `ps aux | grep nfd` to ensure the NFD is running as a process
  b. run `nfd-status` to ensure the NFD is publishing its routing tables
  c. control start and stop with `nfd-start`/`nfd-stop` or `systemctl ... nfd` (if using MI-built NFD)

### Configure
 
For non-production use (e.g. unsecured development) edit your `/etc/ndn/nfd.conf` file while the NFD is stopped:

1. Under `authorizations`, `authorize`, `certfile any`, `privileges`: add a `fib` entry to allow users to register prefixes without a specific cert file--this should change in production to limit registration to only clients with the right certificate
2. Uncomment the `localhop_security` block (the one allowing `any` trust anchor) to allow remote prefix registration and to allow this without a certificate--this should change in production, probably removed because all NFD communication will be local
3. Ensure that the default strategies set `/` to `/localhost/nfd/strategy/multicast`; this is necessary for channels to locally communicate with each other.
