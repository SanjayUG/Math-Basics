# SSC CGL Tier 2 – Mensuration Formula Handbook

# 1. 2D Mensuration – Plane Figures

## 1.1 Square

```mermaid
flowchart TB
    A["A"] --- B["B"]
    A --- D["D"]
    B --- C["C"]
    D --- C
```

Let side = `a`, diagonal = `d`

| Property | Formula |
|---|---|
| Area | `a²` |
| Perimeter | `4a` |
| Diagonal | `a√2` |
| Area using diagonal | `d²/2` |
| Side using diagonal | `d/√2` |
| Inradius | `a/2` |
| Circumradius | `a/√2` |

**Important:**
- Ratio of diagonal to side = `√2 : 1`
- If side is doubled, area becomes 4 times.
- If side is tripled, area becomes 9 times.

---

## 1.2 Rectangle

```mermaid
flowchart TB
    A["A"] --- B["B"]
    A --- D["D"]
    B --- C["C"]
    D --- C
```

Let length = `l`, breadth = `b`, diagonal = `d`

| Property | Formula |
|---|---|
| Area | `l × b` |
| Perimeter | `2(l + b)` |
| Diagonal | `√(l² + b²)` |
| Length | `√(d² - b²)` |
| Breadth | `√(d² - l²)` |

**Important:**
- Diagonals of a rectangle are equal.
- Diagonals bisect each other.
- A rectangle is cyclic.
- Circumradius = `d/2`.

---

## 1.3 Triangle

```mermaid
flowchart TB
    A["A"] --- B["B"]
    B --- C["C"]
    C --- A
    D["D: Foot of perpendicular"] -.-> B
```

Let sides = `a, b, c`, base = `b`, height = `h`

| Property | Formula |
|---|---|
| Area | `½ × base × height` |
| Perimeter | `a + b + c` |
| Semi-perimeter | `s = (a+b+c)/2` |
| Heron's Formula | `√[s(s-a)(s-b)(s-c)]` |
| Inradius | `r = Area/s` |
| Circumradius | `R = abc/(4 × Area)` |

### Equilateral Triangle

Let each side = `a`

| Property | Formula |
|---|---|
| Area | `√3a²/4` |
| Height | `√3a/2` |
| Perimeter | `3a` |
| Inradius | `a/(2√3)` |
| Circumradius | `a/√3` |
| Ratio of inradius to circumradius | `1 : 2` |

### Isosceles Triangle

Let equal sides = `a`, base = `b`

- Height = `√(a² - b²/4)`
- Area = `(b/4)√(4a²-b²)`

### Right-Angled Triangle

Let perpendicular sides = `a, b`, hypotenuse = `c`

- Pythagoras theorem: `c² = a² + b²`
- Area = `½ab`
- Circumradius = `c/2`
- Inradius = `(a+b-c)/2`

**Important Pythagorean Triplets:**

- `(3, 4, 5)`
- `(5, 12, 13)`
- `(7, 24, 25)`
- `(8, 15, 17)`
- `(9, 40, 41)`
- `(12, 35, 37)`

Multiples of these triplets are also valid.

---

## 1.4 Parallelogram

```mermaid
flowchart TB
    A["A"] --- B["B"]
    B --- C["C"]
    C --- D["D"]
    D --- A
    E["Height h"] -.-> A
```

Let adjacent sides = `a, b`, height = `h`, angle = `θ`

| Property | Formula |
|---|---|
| Area | `Base × Height` |
| Area using sides | `ab sin θ` |
| Perimeter | `2(a+b)` |
| Height | `Area/Base` |

**Important Properties:**
- Opposite sides are equal and parallel.
- Opposite angles are equal.
- Diagonals bisect each other.
- Adjacent angles add up to 180°.
- Diagonal² sum = `2(a²+b²)`.

---

## 1.5 Trapezium

```mermaid
flowchart TB
    A["A"] --- B["B"]
    B --- C["C"]
    C --- D["D"]
    D --- A
    E["Height h"] -.-> D
```

Let parallel sides = `a, b`, other sides = `c, d`, height = `h`

| Property | Formula |
|---|---|
| Area | `½(a+b)h` |
| Perimeter | `a+b+c+d` |
| Midline | `(a+b)/2` |
| Height | `2 × Area/(a+b)` |

### Isosceles Trapezium

If non-parallel sides are equal:

- Area = `½(a+b)h`
- Each diagonal = `√(h² + ((a+b)/2)²)`
- Diagonals are equal.
- Base angles are equal.

---

## 1.6 Rhombus

```mermaid
flowchart TB
    A["A"] --- B["B"]
    B --- C["C"]
    C --- D["D"]
    D --- A
    A --- C
    B --- D
```

Let side = `a`, diagonals = `d₁, d₂`

| Property | Formula |
|---|---|
| Area | `½ × d₁ × d₂` |
| Area using side and height | `a × h` |
| Perimeter | `4a` |
| Diagonal relationship | `d₁² + d₂² = 4a²` |

**Important:**
- All sides are equal.
- Diagonals bisect each other at 90°.
- Diagonals bisect opposite angles.

---

## 1.7 Circle

```mermaid
flowchart TB
    A["Circle"] --- B["Centre O"]
    B --- C["Radius r"]
    B --- D["Diameter d"]
```

Let radius = `r`, diameter = `d`

| Property | Formula |
|---|---|
| Area | `πr²` |
| Circumference | `2πr` |
| Diameter | `2r` |
| Radius | `d/2` |
| Area using diameter | `πd²/4` |

### Semicircle

- Area = `πr²/2`
- Perimeter = `πr + 2r`
- Curved surface length = `πr`

### Quadrant

- Area = `πr²/4`
- Perimeter = `πr/2 + 2r`

### Sector

Let central angle = `θ`

- Area = `(θ/360) × πr²`
- Arc length = `(θ/360) × 2πr`
- Perimeter = `2r + Arc length`

### Circular Segment

- Minor segment area = Sector area − Triangle area
- Major segment area = Circle area − Minor segment area

### Ring / Circular Path

Let outer radius = `R`, inner radius = `r`

- Area = `π(R²-r²)`
- Width of path = `R-r`

**Important Circle Properties:**
- Equal chords subtend equal angles at the centre.
- Perpendicular from centre to chord bisects the chord.
- Angle in a semicircle = 90°.
- Opposite angles of a cyclic quadrilateral add up to 180°.
- Tangent is perpendicular to radius at point of contact.
- Tangents drawn from an external point are equal.

---

## 1.8 Regular Polygon

For a regular polygon with `n` sides and side length `a`:

| Property | Formula |
|---|---|
| Sum of interior angles | `(n-2) × 180°` |
| Each interior angle | `[(n-2) × 180°]/n` |
| Each exterior angle | `360°/n` |
| Number of diagonals | `n(n-3)/2` |
| Perimeter | `na` |
| Area | `½ × Perimeter × Apothem` |

### Important Regular Polygons

**Equilateral Triangle**
- Area = `√3a²/4`

**Square**
- Area = `a²`

**Regular Hexagon**
- Perimeter = `6a`
- Area = `3√3a²/2`
- Each interior angle = `120°`
- Number of diagonals = `9`

---

# 2. 3D Mensuration – Solid Figures

## 2.1 Cube

Let side = `a`

| Property | Formula |
|---|---|
| Volume | `a³` |
| Lateral Surface Area (LSA) | `4a²` |
| Total Surface Area (TSA) | `6a²` |
| Face diagonal | `a√2` |
| Body diagonal | `a√3` |
| Sum of all edges | `12a` |

**Important:**
- All faces are squares.
- All edges are equal.
- LSA : TSA = `2 : 3`.

---

## 2.2 Cuboid

Let length = `l`, breadth = `b`, height = `h`

| Property | Formula |
|---|---|
| Volume | `lbh` |
| LSA | `2h(l+b)` |
| TSA | `2(lb+bh+hl)` |
| Diagonal | `√(l²+b²+h²)` |
| Sum of all edges | `4(l+b+h)` |

**Important:**
- Opposite faces are equal.
- All angles are 90°.
- Space diagonal = `√(l²+b²+h²)`.

---

## 2.3 Cylinder

Let radius = `r`, height = `h`

| Property | Formula |
|---|---|
| Volume | `πr²h` |
| Curved Surface Area (CSA) | `2πrh` |
| Total Surface Area (TSA) | `2πr(r+h)` |
| Base area | `πr²` |

**Hollow Cylinder:**

Let outer radius = `R`, inner radius = `r`, height = `h`

- Volume of material = `πh(R²-r²)`
- Outer CSA = `2πRh`
- Inner CSA = `2πrh`
- Total surface area (including both ends) = `2πh(R+r) + 2π(R²-r²)`

---

## 2.4 Cone

Let radius = `r`, height = `h`, slant height = `l`

| Property | Formula |
|---|---|
| Volume | `⅓πr²h` |
| CSA | `πrl` |
| TSA | `πr(l+r)` |
| Slant height | `√(r²+h²)` |
| Base area | `πr²` |

**Important:**
- Cone volume = One-third of the volume of a cylinder with the same base and height.
- Slant height is greater than vertical height.

---

## 2.5 Sphere

Let radius = `r`

| Property | Formula |
|---|---|
| Volume | `4πr³/3` |
| Surface Area | `4πr²` |
| Diameter | `2r` |

**Important:**
- A sphere has no edges or vertices.
- Every point on its surface is at equal distance from the centre.

---

## 2.6 Hemisphere

Let radius = `r`

| Property | Formula |
|---|---|
| Volume | `2πr³/3` |
| CSA | `2πr²` |
| TSA | `3πr²` |
| Base area | `πr²` |

**Important:**
- Hemisphere volume = Half of sphere volume.
- TSA includes the circular base.

---

## 2.7 Frustum of a Cone

Let:
- Larger radius = `R`
- Smaller radius = `r`
- Height = `h`
- Slant height = `l`

| Property | Formula |
|---|---|
| Volume | `⅓πh(R²+r²+Rr)` |
| CSA | `π(R+r)l` |
| TSA | `π(R+r)l + π(R²+r²)` |
| Slant height | `√[h²+(R-r)²]` |

**Important:**
- Frustum is obtained by cutting a cone parallel to its base.
- Volume = Volume of larger cone − Volume of smaller cone.

---

## 2.8 Prism

Let base area = `B`, base perimeter = `P`, height = `h`

| Property | Formula |
|---|---|
| Volume | `B × h` |
| LSA | `P × h` |
| TSA | `P × h + 2B` |

---

## 2.9 Pyramid

Let base area = `B`, base perimeter = `P`, vertical height = `h`

| Property | Formula |
|---|---|
| Volume | `⅓Bh` |
| LSA (regular pyramid) | `½Pl` |
| TSA | `LSA + B` |

Here `l` = slant height of the triangular face.

---

# 3. Combination and Conversion of Solids

### Important Rules

1. When two solids are joined:
   - Total volume = Sum of individual volumes.
   - Surface area depends on the faces that remain exposed.

2. When a solid is melted and recast:
   - Volume before melting = Volume after recasting.
   - If one solid is converted into several smaller solids:

   `Original volume = Number of smaller solids × Volume of one smaller solid`

3. When a sphere is melted into smaller spheres:

   `R³ = n × r³`

   Where:
   - `R` = Original sphere radius
   - `r` = Smaller sphere radius
   - `n` = Number of smaller spheres

4. When a cylinder is melted into cones:

   `πR²H = n × (⅓πr²h)`

5. When a cube is melted into smaller cubes:

   `a³ = n × b³`

---

# 4. Important Mensuration Shortcuts

## 4.1 Change in Dimensions

| Change | Effect on Area | Effect on Volume |
|---|---|---|
| Dimension doubled | 4 times (similar figures) | 8 times |
| Dimension tripled | 9 times (similar figures) | 27 times |
| Dimension halved | 1/4 | 1/8 |
| Dimension increased by 10% | 21% increase | 33.1% increase |
| Dimension decreased by 10% | 19% decrease | 27.1% decrease |

These relationships apply when all corresponding linear dimensions change in the same proportion.

## 4.2 Ratio of Similar Figures

If the ratio of corresponding sides is `a:b`:

- Ratio of perimeters = `a:b`
- Ratio of areas = `a²:b²`
- Ratio of volumes = `a³:b³`

## 4.3 Path Around a Rectangle

For a rectangular field with length `l`, breadth `b`, and uniform path width `x`:

**Path outside:**

`Area of path = (l+2x)(b+2x) - lb`

**Path inside:**

`Area of path = lb - (l-2x)(b-2x)`

## 4.4 Path Around a Circle

Let outer radius = `R`, inner radius = `r`

`Area of path = π(R²-r²)`

## 4.5 Water Level in a Container

When an object is completely submerged:

`Rise in water level = Volume of object / Base area of container`

For a cylindrical container:

`Rise = Volume of object / πr²`

---

# 5. Important Unit Conversions

| Unit | Conversion |
|---|---|
| 1 metre | 100 centimetres |
| 1 kilometre | 1000 metres |
| 1 m² | 10,000 cm² |
| 1 hectare | 10,000 m² |
| 1 km² | 10,00,000 m² |
| 1 m³ | 10,00,000 cm³ |
| 1 litre | 1000 cm³ |
| 1 millilitre | 1 cm³ |

---

# 6. Quick Revision – Most Important Formulas

| Shape | Area / Volume |
|---|---|
| Square | `a²` |
| Rectangle | `lb` |
| Triangle | `½bh` |
| Equilateral triangle | `√3a²/4` |
| Parallelogram | `bh` |
| Trapezium | `½(a+b)h` |
| Rhombus | `½d₁d₂` |
| Circle | `πr²` |
| Cube | `a³` |
| Cuboid | `lbh` |
| Cylinder | `πr²h` |
| Cone | `⅓πr²h` |
| Sphere | `4πr³/3` |
| Hemisphere | `2πr³/3` |
| Frustum | `⅓πh(R²+r²+Rr)` |

---

# 7. Important Exam Reminders

- Always check whether the question asks for CSA, LSA or TSA.
- Use the correct units for area and volume.
- In melting and recasting questions, volume remains constant.
- In questions involving similar solids, remember the square and cube ratios.
- For a cone, use slant height for CSA and vertical height for volume.
- For a hemisphere, remember that TSA includes the base.
- For a circular path, subtract the smaller circle's area from the larger circle's area.
- For a combination of solids, exclude the surfaces that become internal after joining.

**End of SSC CGL Mensuration Formula Handbook.**
