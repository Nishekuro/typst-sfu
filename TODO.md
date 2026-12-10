# Сырость Typst

1. Получать реальный "интервал в одну строку" через что-то вроде `linebreak.width`. Расстояние, кратное текущему `linebreak` необходимо для глобального определения `block.above` и `block.below`.
  - issue 4224
  - issue 1221
  - issue 1306
  - issue 1003
  - issue 5225
  - пакет `gridblock`
2. Номер `math.equeation.where(block: true)` быть отдельной сущностью (`block`или `box`) и иметь собственный API настройки `text(size)`.
  - issue 380
  - прецедент `figure.caption` - уже отдельный элемент
3. Typst имеет 3 вида списков: `list`, `emum` и `terms`. Первые 2 имеют поля `marker-align` и `number-align` соответственно, и поле `hanging-indent` в них принципиально не возможно. Потому необходимо оба первых типа полностью переопределять в `terms` через `show`. Однако `terms` (и остальные тоже) не умеют определять свой `level`
  - issue 5751
  - issue 5998

# TODO

## По Typst

- посмотреть исходный код `block`
- посмотреть разницу между `block.above` и `block.below` и `pad.top` и `pad.bottom`
- ознакомиться с lssues и пактом `gridblock`

## По библиотеке

- полная автоматизация тире
- исправить списки
- рефакторинг титульника
- добавить в титульник поле для дисциплины
- добавить все вариации тутульника
- добавить [`document`](https://typst.app/docs/reference/model/document/)
- добавить межстрочный интервал 1.5
- добавить рамки
- создание собственного шаблона через `with`
- исправить flake.nix по примеру:
  ```nix
  {
    description = "Шаблон Typst по СТУ 7.5-07-2021 (СФУ)";

    inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";

    outputs = {self, nixpkgs}: let
      inherit (nixpkgs) lib;
      forSystems = lib.genAttrs ["x86_64-linux" "aarch64-linux" "x86_64-darwin" "aarch64-darwin"];

      fonts = pkgs: with pkgs; [liberation_ttf stix-two nerd-fonts.jetbrains-mono];
      fontPaths = pkgs: lib.makeSearchPath "share/fonts" (fonts pkgs);

      src = lib.fileset.toSource {
        root = ./.;
        fileset = lib.fileset.unions [
          ./lib.typ
          ./titlepage.typ
          ./README.md
          ./SKILL.md
          ./LICENSE
          ./examples
        ];
      };

      # Дерево поставки. examples/typst-sfu материализуется копией:
      # symlink ../ не переживает распаковку на Windows и загрузку в typst.app.
      tree = pkgs:
        pkgs.runCommand "typst-sfu" {} ''
          mkdir -p $out
          cp ${src}/{lib.typ,titlepage.typ,README.md,SKILL.md,LICENSE} $out/
          cp -r --no-preserve=mode ${src}/examples $out/examples
          rm -f $out/examples/typst-sfu
          mkdir $out/examples/typst-sfu
          cp $out/{lib.typ,titlepage.typ} $out/examples/typst-sfu/
          find $out -exec touch -h -d @0 {} +
        '';

      staged = pkgs:
        pkgs.runCommand "typst-sfu-staged" {} ''
          cp -r --no-preserve=mode ${tree pkgs} typst-sfu
        '';
    in {
      packages = forSystems (system: let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        default = tree pkgs;

        zip =
          pkgs.runCommand "typst-sfu.zip" {
            nativeBuildInputs = [pkgs.zip];
          } ''
            cp -r --no-preserve=mode ${tree pkgs} typst-sfu
            find typst-sfu -type f | LC_ALL=C sort | zip -X -9 -q $out -@
          '';

        tarXz =
          pkgs.runCommand "typst-sfu.tar.xz" {
            nativeBuildInputs = [pkgs.gnutar pkgs.xz];
          } ''
            cp -r --no-preserve=mode ${tree pkgs} typst-sfu
            tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner \
              -cJf $out typst-sfu
          '';
      });

      checks = forSystems (system: let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        examples =
          pkgs.runCommand "typst-sfu-examples" {
            nativeBuildInputs = [pkgs.typst];
            TYPST_FONT_PATHS = fontPaths pkgs;
          } ''
            mkdir -p $out
            cd ${tree pkgs}
            typst compile --root . --ignore-system-fonts \
              examples/main.typ $out/main.pdf
            typst compile --root . --ignore-system-fonts \
              examples/main_with_local_template.typ $out/local-template.pdf
          '';

        format =
          pkgs.runCommand "typst-sfu-format" {
            nativeBuildInputs = [pkgs.typstyle];
          } ''
            typstyle --check ${src}/lib.typ ${src}/titlepage.typ ${src}/examples
            touch $out
          '';
      });

      devShells = forSystems (system: let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        default = pkgs.mkShell {
          packages = with pkgs; [typst typstyle tinymist zip];
          TYPST_FONT_PATHS = fontPaths pkgs;
        };
      });

      formatter = forSystems (system: nixpkgs.legacyPackages.${system}.alejandra);
    };
  }
  ```
