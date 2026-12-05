# Import via Flake (Recommended)

## Imports
First add immurok-nix to your flake.nix imports

```nix
immurok-nix.url = "github:sebtech33/immurok-nix";
```

<details>
  <summary>Example</summary>

  ```nix
  {
    inputs = {
      nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
      immurok-nix.url = "github:sebtech33/immurok-nix";
    };
  }
  ```
</details>

## Outputs
Then add the immurok-nix module to the outputs

```nix
outputs = { nixpkgs, immurok-nix, ... }:
```

<details>
  <summary>Example</summary>

  ```nix
  outputs = { nixpkgs, immurok-nix, ... }: {
    nixosConfigurations.<your-hostname> = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        immurok-nix.nixosModules.default
        ./configuration.nix
      ];
    };
  };
  ```
</details>

## Enable the service
Enable immurok service:
```nix
{
  services.immurok.enable = true;
}
```

<details>
  <summary>Example with custom options</summary>

  ```nix
  {
    services.immurok = {
      enable = true;
      gui = false;
    };
  }
  ```
</details>

## Full example
<details>
  <summary>Click to show full example</summary>
  
  ```nix
  {
    inputs = {
      nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
      immurok-nix.url = "github:sebtech33/immurok-nix";
    };

    outputs = { nixpkgs, immurok-nix, ... }: {
      nixosConfigurations.<your-hostname> = nixpkgs.lib.nixosSystem {
        system = "x86_64-linux";
        modules = [
          immurok-nix.nixosModules.default
          ./configuration.nix
        ];
      };
    };
  }
  ```
</details>

<br>

# Import locally
## Download the file to your local nix configuration path.

```nix
wget -O immurok.nix "https://raw.githubusercontent.com/sebtech33/immurok-nix/refs/heads/main/modules/immurok.nix"
```

> [!NOTE]
> This downloads the file to the path your already in, so either change the path to where its downloaded to or change to the directory to where you want to store the file.

Now just import the file into you configuration and enable the service like this:
```nix
{
  imports = [
    ...
    ./immurok.nix
  ];
}
```

Then enable immurok service:
```nix
{
  services.immurok.enable = true;
}
```

<details>
  <summary>Example with custom options</summary>

  ```nix
  {
    services.immurok = {
      enable = true;
      gui = false;
    };
  }
  ```
</details>

<br>

# Import inline in configuration.nix
Since everything is in one file it is possible to do, but the file is long. It contains almost 400 lines of code, so if you want everything locally I would only recommend importing the file. My recommendation is using it as a flake as its the most simple way to do it.