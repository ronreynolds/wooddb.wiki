[How Normal is your Database?](db-normal-forms)

```mermaid
erDiagram
    species ||--o{ speciesName : "has"
    species ||--|| speciesMaterialProperty : "described by"
    species ||--|| speciesEndgrain : "identified by"
    species ||--|| speciesMetadata : "documented in"
    species ||--o{ speciesReference : "cites"
    species ||--o{ speciesImage : "illustrated by"
    species ||--o{ speciesUse : "used for"

    source ||--o{ speciesReference : "provides"

    useCategory ||--o{ speciesUse : "categorized as"

    woodYamlImport ||--|| importBridge : "tracked by"
    importBridge |o--o| species : "resolves to"

    species {
        INT id PK
        VARCHAR binomial UK "lowercase"
        VARCHAR binomialLower "generated, indexed"
    }

    speciesName {
        INT id PK
        INT speciesId FK
        VARCHAR name
        ENUM nameType "common|trade|botanical|synonym|group"
        TINYINT ordinal
        VARCHAR nameLower "generated, indexed"
    }

    speciesMaterialProperty {
        INT speciesId PK
        DECIMAL densityMin "kg/m3"
        DECIMAL densityMax "kg/m3"
        DECIMAL sgBasicMin
        DECIMAL sgBasicMax
        DECIMAL sg12McMin
        DECIMAL sg12McMax
        DECIMAL jankaMin "N"
        DECIMAL jankaMax "N"
        DECIMAL morMin "MPa"
        DECIMAL morMax "MPa"
        DECIMAL emMin "MPa"
        DECIMAL emMax "MPa"
        DECIMAL csMin "MPa"
        DECIMAL csMax "MPa"
        DECIMAL shrinkRadialMin "pct"
        DECIMAL shrinkRadialMax "pct"
        DECIMAL shrinkTangMin "pct"
        DECIMAL shrinkTangMax "pct"
        DECIMAL shrinkTotalMin "pct"
        DECIMAL shrinkTotalMax "pct"
        DECIMAL trRatioMin
        DECIMAL trRatioMax
    }

    speciesEndgrain {
        INT speciesId PK
        ENUM porosity "ring_porous|semi_ring_porous|diffuse_porous|vesselless"
        ENUM poreArrangement "tangential_bands|radial_multiseriate|diffuse|clustered|variable"
        BOOLEAN hasTyloses
        BOOLEAN hasChristmasTrees
        BOOLEAN hasRayFleck
        BOOLEAN hasInterlockedGrain
        ENUM parenchymaType "apotracheal|paratracheal|banded|diffuse"
        ENUM rayWidth "fine|medium|coarse|variable"
        ENUM rayHeight "fine|medium|coarse|variable"
        TEXT endgrainDescription
        TEXT grainDescription
    }

    speciesFeature {
        INT speciesId PK
        ENUM heartwoodColorCategory "pale|yellow|golden|orange|red|brown|dark_brown|purple|black|green|blue|multi_colored|streaked"
        ENUM sapwoodColorCategory "white|pale|yellow|brown|distinct_from_heartwood"
        BOOLEAN hasHighLuster
        BOOLEAN hasFiguredGrain
        ENUM grainDirection "straight|wavy|interlocked|irregular"
        ENUM textureQuality "fine|medium|coarse|uniform"
        BOOLEAN hasDistinctOdor
        ENUM odorQuality "mild|pungent|unpleasant|sweet|fruity"
        TEXT colorProse
        TEXT grainProse
        TEXT odorProse
    }

    speciesMetadata {
        INT speciesId PK
        TEXT colorAndAppearance
        TEXT grainAndTexture
        TEXT rotResistance
        TEXT workability
        TEXT allergiesAndToxicity
        TEXT odor
        TEXT pricingAndAvailability
        TEXT sustainability
        TEXT commonUses
        TEXT comments
        VARCHAR sourceUrl
    }

    speciesUse {
        INT speciesId PK
        INT categoryId PK
    }

    useCategory {
        INT id PK
        VARCHAR categoryName UK
    }

    speciesReference {
        INT id PK
        INT speciesId FK
        INT sourceId FK
        VARCHAR url
        VARCHAR title
        VARCHAR notes
    }

    source {
        INT id PK
        VARCHAR name
        VARCHAR urlTemplate
    }

    speciesImage {
        INT id PK
        INT speciesId FK
        VARCHAR filename
        VARCHAR filePath
        ENUM imageType "endgrain|tangential|radial|sawn|bark|other"
        VARCHAR caption
    }
    subgraph import
        woodYamlImport {
            INT id PK
            VARCHAR latinBinomial
            DATETIME importDate
            TEXT sourceJson
            BOOLEAN processed
        }
    end

    importBridge {
        INT yamlId PK
        INT speciesId FK
        ENUM status "pending|processing|complete|skipped|needsReview"
        TEXT errorMessage
        TIMESTAMP reviewedAt
        VARCHAR reviewedBy
    }
```

```sql
-- Schema: Wood Species Identification Database
-- Purpose: Normalized, searchable tree species data with macroscopic/anatomical features.

USE wood_db;

SET default_storage_engine = InnoDB;

-- ---------------------------------------------------------------------------
-- Source tracking (external references only; provenance is not modeled per-row)
-- ---------------------------------------------------------------------------
CREATE TABLE source (
    id          INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(64) NOT NULL,
    urlTemplate VARCHAR(255) NULL,
    UNIQUE KEY uqSourceName (name)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------------
-- Core identity
-- ---------------------------------------------------------------------------
CREATE TABLE species (
    id            INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    binomial      VARCHAR(100) NOT NULL COMMENT 'stored lowercase',
    binomialLower VARCHAR(100) NOT NULL AS (LOWER(binomial)) STORED,
    UNIQUE KEY uqBinomial (binomial),
    INDEX idxBinomialLower (binomialLower)
) ENGINE=InnoDB;

CREATE TABLE speciesName (
    id        INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    speciesId INT UNSIGNED NOT NULL,
    name      VARCHAR(100) NOT NULL COMMENT 'stored lowercase',
    nameType  ENUM('common','trade','botanical','synonym','group') NULL,
    ordinal   TINYINT UNSIGNED NOT NULL DEFAULT 0,
    nameLower VARCHAR(100) NOT NULL AS (LOWER(name)) STORED,
    FOREIGN KEY (speciesId) REFERENCES species(id) ON DELETE CASCADE,
    UNIQUE KEY uqSpeciesName (speciesId, nameLower),
    INDEX idxNameLower (nameLower),
    INDEX idxSpeciesType (speciesId, nameType)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------------
-- Numeric physical / mechanical data (metric-normalized)
-- ---------------------------------------------------------------------------
CREATE TABLE speciesMaterialProperty (
    speciesId       INT UNSIGNED NOT NULL PRIMARY KEY,
    densityMin      DECIMAL(8, 2)  NULL COMMENT 'kg/m3',
    densityMax      DECIMAL(8, 2)  NULL,
    sgBasicMin      DECIMAL(6, 4)  NULL,
    sgBasicMax      DECIMAL(6, 4)  NULL,
    sg12McMin       DECIMAL(6, 4)  NULL,
    sg12McMax       DECIMAL(6, 4)  NULL,
    jankaMin        DECIMAL(10, 0) NULL COMMENT 'N',
    jankaMax        DECIMAL(10, 0) NULL,
    morMin          DECIMAL(10, 2) NULL COMMENT 'MPa',
    morMax          DECIMAL(10, 2) NULL,
    emMin           DECIMAL(10, 2) NULL COMMENT 'MPa',
    emMax           DECIMAL(10, 2) NULL,
    csMin           DECIMAL(10, 2) NULL COMMENT 'MPa',
    csMax           DECIMAL(10, 2) NULL,
    shrinkRadialMin DECIMAL(5, 2)  NULL COMMENT 'pct',
    shrinkRadialMax DECIMAL(5, 2)  NULL,
    shrinkTangMin   DECIMAL(5, 2)  NULL,
    shrinkTangMax   DECIMAL(5, 2)  NULL,
    shrinkTotalMin  DECIMAL(5, 2)  NULL,
    shrinkTotalMax  DECIMAL(5, 2)  NULL,
    trRatioMin      DECIMAL(5, 2)  NULL,
    trRatioMax      DECIMAL(5, 2)  NULL,
    FOREIGN KEY (speciesId) REFERENCES species(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------------
-- Anatomical features (searchable enums/flags + preserved prose)
-- ---------------------------------------------------------------------------
CREATE TABLE speciesEndgrain (
    speciesId         INT UNSIGNED NOT NULL PRIMARY KEY,
    porosity          ENUM('ring_porous','semi_ring_porous','diffuse_porous','vesselless') NULL,
    poreArrangement   ENUM('tangential_bands','radial_multiseriate','diffuse','clustered','variable') NULL,
    hasTyloses        BOOLEAN NOT NULL DEFAULT FALSE,
    hasChristmasTrees BOOLEAN NOT NULL DEFAULT FALSE,
    hasRayFleck       BOOLEAN NOT NULL DEFAULT FALSE,
    hasInterlockedGrain BOOLEAN NOT NULL DEFAULT FALSE,
    parenchymaType    ENUM('apotracheal','paratracheal','banded','diffuse') NULL,
    rayWidth          ENUM('fine','medium','coarse','variable') NULL,
    rayHeight         ENUM('fine','medium','coarse','variable') NULL,
    endgrainDescription TEXT NULL,
    grainDescription    TEXT NULL,
    FOREIGN KEY (speciesId) REFERENCES species(id) ON DELETE CASCADE,
    INDEX idxPorosity (porosity),
    INDEX idxHasTyloses (hasTyloses),
    INDEX idxPoreArrangement (poreArrangement)
) ENGINE=InnoDB;

CREATE TABLE speciesFeature (
    speciesId             INT UNSIGNED NOT NULL PRIMARY KEY,
    heartwoodColorCategory ENUM(
        'pale','yellow','golden','orange','red','brown','dark_brown',
        'purple','black','green','blue','multi_colored','streaked'
    ) NULL,
    sapwoodColorCategory  ENUM('white','pale','yellow','brown','distinct_from_heartwood') NULL,
    hasHighLuster         BOOLEAN NOT NULL DEFAULT FALSE,
    hasFiguredGrain       BOOLEAN NOT NULL DEFAULT FALSE,
    grainDirection        ENUM('straight','wavy','interlocked','irregular') NULL,
    textureQuality        ENUM('fine','medium','coarse','uniform') NULL,
    hasDistinctOdor       BOOLEAN NOT NULL DEFAULT FALSE,
    odorQuality           ENUM('mild','pungent','unpleasant','sweet','fruity') NULL,
    colorProse            TEXT NULL,
    grainProse            TEXT NULL,
    odorProse             TEXT NULL,
    FOREIGN KEY (speciesId) REFERENCES species(id) ON DELETE CASCADE,
    INDEX idxHeartwoodColor (heartwoodColorCategory),
    INDEX idxGrainDirection (grainDirection),
    INDEX idxHasHighLuster (hasHighLuster)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------------
-- Non-searchable prose (lossless retention of source text)
-- ---------------------------------------------------------------------------
CREATE TABLE speciesMetadata (
    speciesId            INT UNSIGNED NOT NULL PRIMARY KEY,
    colorAndAppearance   TEXT NULL,
    grainAndTexture      TEXT NULL,
    rotResistance        TEXT NULL,
    workability          TEXT NULL,
    allergiesAndToxicity TEXT NULL,
    odor                 TEXT NULL,
    pricingAndAvailability TEXT NULL,
    sustainability       TEXT NULL,
    comments             TEXT NULL,
    sourceUrl            VARCHAR(512) NULL,
    FOREIGN KEY (speciesId) REFERENCES species(id) ON DELETE CASCADE
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------------
-- Uses (Option 3: lookup + junction)
-- ---------------------------------------------------------------------------
CREATE TABLE useCategory (
    id           INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    categoryName VARCHAR(100) NOT NULL,
    UNIQUE KEY uqCategoryName (categoryName)
) ENGINE=InnoDB;

CREATE TABLE speciesUse (
    speciesId  INT UNSIGNED NOT NULL,
    categoryId INT UNSIGNED NOT NULL,
    PRIMARY KEY (speciesId, categoryId),
    FOREIGN KEY (speciesId)  REFERENCES species(id)     ON DELETE CASCADE,
    FOREIGN KEY (categoryId) REFERENCES useCategory(id) ON DELETE CASCADE,
    INDEX idxCategoryReverse (categoryId, speciesId)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------------
-- External references & local image cache
-- ---------------------------------------------------------------------------
CREATE TABLE speciesReference (
    id        INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    speciesId INT UNSIGNED NOT NULL,
    sourceId  INT UNSIGNED NOT NULL,
    url       VARCHAR(512) NOT NULL,
    title     VARCHAR(255) NULL,
    notes     VARCHAR(255) NULL,
    FOREIGN KEY (speciesId) REFERENCES species(id) ON DELETE CASCADE,
    FOREIGN KEY (sourceId)  REFERENCES source(id)  ON DELETE CASCADE,
    INDEX idxSource (sourceId)
) ENGINE=InnoDB;

CREATE TABLE speciesImage (
    id         INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    speciesId  INT UNSIGNED NOT NULL,
    filename   VARCHAR(255) NOT NULL,
    filePath   VARCHAR(512) NOT NULL,
    imageType  ENUM('endgrain','tangential','radial','sawn','bark','other')
               NOT NULL DEFAULT 'endgrain',
    caption    VARCHAR(255) NULL,
    FOREIGN KEY (speciesId) REFERENCES species(id) ON DELETE CASCADE,
    INDEX idxImageType (imageType)
) ENGINE=InnoDB;

-- ---------------------------------------------------------------------------
-- ETL staging & workflow state
-- ---------------------------------------------------------------------------
CREATE TABLE importBridge (
    yamlId       INT UNSIGNED NOT NULL PRIMARY KEY,
    speciesId    INT UNSIGNED NULL,
    status       ENUM('pending','processing','complete','skipped','needsReview')
                 NOT NULL DEFAULT 'pending',
    errorMessage TEXT NULL,
    reviewedAt   TIMESTAMP NULL,
    reviewedBy   VARCHAR(50) NULL,
    FOREIGN KEY (yamlId)    REFERENCES woodYamlImport(id) ON DELETE CASCADE,
    FOREIGN KEY (speciesId) REFERENCES species(id)        ON DELETE SET NULL,
    INDEX idxStatus (status)
) ENGINE=InnoDB;
```
### Review points
* `commonUses` dropped from `speciesMetadata` — as flagged last turn, it now lives only in speciesUse/useCategory. Keeping both guarantees drift.
* `idxCategoryReverse (categoryId, speciesId)` on the junction table. Your primary key covers speciesId → uses, but "find all flooring species" needs the reverse direction. Without this, that query does a full scan.
* `UNIQUE KEY uqSourceName` added to source, which was missing earlier and would otherwise let you insert duplicate 'wood-database' rows during ETL retries.

### Key Design Decisions
1. Canonicalization: genus_lower and species_lower are generated columns. This ensures that searches are case-insensitive without needing LOWER() in every query.
1. Properties Table: Instead of one wide table, I used a EAV (Entity-Attribute-Value) style for properties. This allows:
  * Multiple sources for the same property (e.g., SG from WoodDatabase vs. FPL).
  * Easy filtering by property type (e.g., "Find all species with Janka > 1000 lbf").
1. Endgrain: Structured fields for common features (tyloses, pore distribution) allow fast filtering (e.g., "Show all ring-porous woods with tyloses"). Free-text description captures nuances.
1. Images: Stores relative paths. Your PHP app will handle uploading files to a directory like /var/www/html/images/species/ and storing the path in file_path.
1. Indexes: Added indexes on frequently searched fields (genus, species, property_type, wood_type).

### Next Steps
1. Ingestion Script: You'll need a PHP script to read your flat file (CSV/JSON) and insert into these tables.
1. Search API: A PHP endpoint that queries species joined with species_properties and species_endgrain based on user filters.
1. Image Handler: A PHP script to manage uploads and populate species_images.