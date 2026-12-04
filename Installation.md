# Installation

Start Vulnizard with Docker, NixOS or a build from source, then create the administrator on the setup page with a one-time setup code. The first import of the CVE database starts by itself and takes a while.

For a reverse proxy, HTTPS and the settings, see [Deployment and configuration](Deployment-and-configuration).

## Start with Docker

1. Start the container.

   ```bash
   docker compose up -d
   ```

2. Print the setup code.

   ```bash
   docker compose exec vulnizard vulnizard setup-code
   ```

3. Open `http://localhost:8000` and [create the administrator](#create-the-administrator).

The setup code is also in `docker compose logs vulnizard`.

## Start on NixOS

1. Add the flake input and the module to the configuration of your host.

   ```nix
   {
     inputs.vulnizard.url = "github:likarum/Vulnizard";

     # in the modules of your host:
     imports = [ inputs.vulnizard.nixosModules.default ];
     services.vulnizard = {
       enable = true;
       baseUrl = "https://vulnizard.example.org";   # https turns on secure cookies
     };
   }
   ```

2. Rebuild the host.
3. Print the setup code.

   ```bash
   sudo vulnizard-admin setup-code
   ```

4. Open the address and [create the administrator](#create-the-administrator).

The other options of the module are in [Deployment and configuration](Deployment-and-configuration#nixos).

## Start from source

1. Clone the repository.

   ```bash
   git clone https://github.com/likarum/Vulnizard.git
   cd Vulnizard
   ```

2. Build the release binary. Cargo writes it to `./target/release/vulnizard`.

   ```bash
   cargo build --release
   ```

3. Start the server. It listens on `http://127.0.0.1:8000` and prints the setup code in its output.

   ```bash
   ./target/release/vulnizard serve
   ```

4. Open the address and [create the administrator](#create-the-administrator).

`vulnizard sync` runs the initial import from the command line when you prefer not to wait for the server to do it. See [Command line](Command-line#synchronize-cve-data).

## Create the administrator

The first visit shows a setup page that creates the administrator. The page asks for the setup code, so that only someone with access to the server can use it.

1. Read the setup code in the server log, or print it with `vulnizard setup-code`.
2. Open the address of the instance.
3. Type the setup code and fill in the account of the administrator. The password follows the [password rules](Accounts-and-sign-in#password-rules).
4. Sign in.

The setup code changes at every start of the server while no account exists. The setup page stays for as long as no administrator can sign in, whatever accounts single sign-on created.

### Create the administrator without the setup page

For an unattended deployment, create the administrator from the command line. The setup page then never opens.

```bash
vulnizard user create admin --admin --password-stdin
```

Without `--password-stdin`, the command prompts for the password.

## Next steps

1. Wait for the first import of the CVE database. The Overview says when the database was last synchronized.
2. [Add the applications you run](Applications-and-triage#add-an-application).
3. [Put a reverse proxy with HTTPS in front](Deployment-and-configuration#reverse-proxy-and-https) before other people use the instance.
