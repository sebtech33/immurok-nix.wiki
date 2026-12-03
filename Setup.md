# Setup

## Import via Flake (Recommended)

### Imports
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
      immurok.url = "github:sebtech33/immurok-nix";
    };
  }
  ```
</details>

---

### Outputs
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

---

### Full example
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