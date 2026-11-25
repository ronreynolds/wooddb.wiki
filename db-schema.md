[How Normal is your Database?](db-normal-forms)

```mermaid
erDiagram
    SPECIES ||--o{ SPECIES_PROPERTIES : "has"
    SPECIES ||--o{ SPECIES_ENDGRAIN : "has"
    SPECIES ||--o{ SPECIES_IMAGES : "has"
    SPECIES ||--o{ SPECIES_RESOURCES : "has"

    SPECIES {
        int id PK
        string genus
        string species
        string variety
        string authority
        string common_name
        string common_name_alt
        string genus_lower
        string species_lower
    }

    SPECIES_PROPERTIES {
        int id PK
        int species_id FK
        enum property_type
        decimal value
        string unit
        string source_name
        string source_url
        decimal moisture_content_pct
        string notes
    }

    SPECIES_ENDGRAIN {
        int id PK
        int species_id FK
        enum wood_type
        enum pore_size
        enum pore_distribution
        decimal pore_size_min_mm
        decimal pore_size_max_mm
        bool has_tyloses
        bool has_christmas_trees
        bool has_vessels
        enum parenchyma_type
        enum parenchyma_abundance
        enum ray_height
        enum ray_width
        bool has_starch_granules
        bool has_resin_tubes
        bool has_interlocked_grain
        string description
    }

    SPECIES_IMAGES {
        int id PK
        int species_id FK
        string filename
        string file_path
        int file_size_bytes
        enum image_type
        string caption
        datetime uploaded_at
    }

    SPECIES_RESOURCES {
        int id PK
        int species_id FK
        enum resource_type
        string url
        string title
        string notes
    }
```

```sql
CREATE DATABASE IF NOT EXISTS tree_species_db;
USE tree_species_db;

-- 1. Core Taxonomy Table
CREATE TABLE species (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    genus VARCHAR(100) NOT NULL,
    species VARCHAR(100) NOT NULL,
    variety VARCHAR(100) DEFAULT NULL, -- Optional: e.g., 'var. rubra'
    authority VARCHAR(255) DEFAULT NULL, -- Who named it (e.g., 'L.' for Linnaeus)
    
    -- Canonicalization: lowercase for consistent searching
    genus_lower VARCHAR(100) NOT NULL AS (LOWER(genus)) STORED,
    species_lower VARCHAR(100) NOT NULL AS (LOWER(species)) STORED,
    variety_lower VARCHAR(100) AS (LOWER(variety)) STORED,
    
    -- Common names
    common_name VARCHAR(255) DEFAULT NULL,
    common_name_alt TEXT DEFAULT NULL, -- JSON array of other common names
    
    UNIQUE KEY uq_taxonomy (genus_lower, species_lower, variety_lower),
    INDEX idx_genus (genus_lower),
    INDEX idx_species (species_lower)
) ENGINE=InnoDB;

-- 2. Physical Properties (Specific Gravity, Hardness, etc.)
-- Split into separate table to allow multiple measurements/sources
CREATE TABLE species_properties (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    species_id INT UNSIGNED NOT NULL,
    
    -- Property type
    property_type ENUM(
        'specific_gravity_air_dry',
        'specific_gravity_oven_dry',
        'janka_hardness_lbf',
        'janka_hardness_n',
        'modulus_of_rupture',
        'compression_strength',
        'shrinkage_total',
        'shrinkage_radial',
        'shrinkage_tangential'
    ) NOT NULL,
    
    -- Value and Unit (even if LBF, we store the unit string for clarity)
    value DECIMAL(10, 4) NOT NULL,
    unit VARCHAR(50) NOT NULL DEFAULT '', -- e.g., 'g/cm3', 'lbf', 'MPa'
    
    -- Source Info
    source_name VARCHAR(255) DEFAULT NULL, -- e.g., 'WoodDatabase', 'US Forest Service'
    source_url VARCHAR(512) DEFAULT NULL,
    moisture_content_pct DECIMAL(5, 2) DEFAULT NULL, -- % MC when measured
    
    -- Quality/Notes
    notes TEXT DEFAULT NULL,
    
    FOREIGN KEY (species_id) REFERENCES species(id) ON DELETE CASCADE,
    INDEX idx_property_type (property_type),
    INDEX idx_value (property_type, value) -- For range queries (e.g., SG between 0.6 and 0.8)
) ENGINE=InnoDB;

-- 3. Endgrain Anatomy
-- Structured fields for key anatomical features
CREATE TABLE species_endgrain (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    species_id INT UNSIGNED NOT NULL,
    
    -- Wood Type
    wood_type ENUM('ring_porous', 'diffuse_porous', 'semi_ring_porous', 'diffuse_stippled', 'non-porous') DEFAULT NULL,
    
    -- Pore Characteristics
    pore_size ENUM('large', 'medium', 'small', 'variable') DEFAULT NULL,
    pore_distribution ENUM('solitary', 'radial_multiseriate', 'clustered', 'diffuse') DEFAULT NULL,
    pore_size_min_mm DECIMAL(6, 3) DEFAULT NULL,
    pore_size_max_mm DECIMAL(6, 3) DEFAULT NULL,
    
    -- Internal Structures
    has_tyloses TINYINT(1) DEFAULT 0,
    has_christmas_trees TINYINT(1) DEFAULT 0, -- Axial parenchyma pattern
    has_vessels TINYINT(1) DEFAULT 1, -- Most trees do
    
    -- Parenchyma
    parenchyma_type ENUM('apotracheal', 'paratracheal', 'both') DEFAULT NULL,
    parenchyma_abundance ENUM('abundant', 'moderate', 'sparse', 'rare') DEFAULT NULL,
    
    -- Rays
    ray_height ENUM('fine', 'medium', 'coarse', 'very_coarse') DEFAULT NULL,
    ray_width ENUM('fine', 'medium', 'coarse') DEFAULT NULL,
    
    -- Other Features
    has_starch_granules TINYINT(1) DEFAULT 0,
    has_resin_tubes TINYINT(1) DEFAULT 0,
    has_interlocked_grain TINYINT(1) DEFAULT 0,
    
    -- Description (free text for nuanced observations)
    description TEXT DEFAULT NULL,
    
    FOREIGN KEY (species_id) REFERENCES species(id) ON DELETE CASCADE,
    INDEX idx_wood_type (wood_type),
    INDEX idx_tyloses (has_tyloses),
    INDEX idx_pore_dist (pore_distribution)
) ENGINE=InnoDB;

-- 4. Image Cache (Local Files)
CREATE TABLE species_images (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    species_id INT UNSIGNED NOT NULL,
    
    -- File Info
    filename VARCHAR(255) NOT NULL, -- e.g., 'quercus_albus_endgrain.jpg'
    file_path VARCHAR(512) NOT NULL, -- Relative path on nginx server
    file_size_bytes INT UNSIGNED DEFAULT NULL,
    
    -- Metadata
    image_type ENUM('endgrain', 'tangential', 'radial', 'sawn', 'bark', 'other') DEFAULT 'endgrain',
    caption TEXT DEFAULT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (species_id) REFERENCES species(id) ON DELETE CASCADE,
    INDEX idx_image_type (image_type)
) ENGINE=InnoDB;

-- 5. External Resources
CREATE TABLE species_resources (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    species_id INT UNSIGNED NOT NULL,
    
    resource_type ENUM('website', 'pdf', 'book', 'dataset', 'other') DEFAULT 'website',
    url VARCHAR(512) NOT NULL,
    title VARCHAR(255) DEFAULT NULL,
    notes TEXT DEFAULT NULL,
    
    FOREIGN KEY (species_id) REFERENCES species(id) ON DELETE CASCADE,
    INDEX idx_url (url(255))
) ENGINE=InnoDB;

-- 6. Search Index View (Optional but helpful)
-- Create a view for quick full-text search if needed
CREATE VIEW species_search_view AS
SELECT 
    s.id,
    CONCAT(s.genus, ' ', s.species) AS full_taxon,
    s.genus,
    s.species,
    s.common_name,
    GROUP_CONCAT(p.property_type SEPARATOR ', ') AS properties_available
FROM species s
LEFT JOIN species_properties p ON s.id = p.species_id
GROUP BY s.id, s.genus, s.species, s.common_name;
```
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