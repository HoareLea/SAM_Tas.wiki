Here is a cleaned-up version for the wiki entry on **SAM Tas**.

### Creating `systemEnergyCentre` from TPD

When creating `systemEnergyCentre` from a TPD file to use as a template, follow these steps:

1. **Run the model first**
   Make sure the file can simulate successfully before using it as a template.

2. **Keep original source files**
   Keep an original copy of the following files:

   * `T3D`
   * `TBD`
   * `TSD`
   * `TPD`

3. **Group each `System Zone` component**
   Each `System Zone` component in the system must be grouped (`Ctrl+G`).
   If a component is already in a group with more than one item, first ungroup it and then group it again correctly.

4. **Make sure each system follows `VentilationSystemType`**
   Each system should match the correct `VentilationSystemType`, for example:

   * `CAV`
   * `VAV`
   * `MVRE`
   * `EOL`
   * `EOC`
   * `NV`

5. **Rename system groups where needed**
   If the system contains two groups, rename them:

   * `supply`
   * `extract`

   This ensures they are assigned correctly.
   If the system already contains both supply and extract together, keep the default naming, as renaming is not relevant in that case.

6. **Use `transfer` for NV and UV**
   For `NV` and `UV` systems, use:

   * `transfer`

7. **Unload the `TSD` file**

8. **Create `systemEnergyCentre` from TPD**
   Use `SAMSystems.FromTPD` to create `systemEnergyCentre`.

9. **Save the object**
   Right-click the created object and use **Save As...**

If you want, I can also turn this into a more polished **internal wiki style version** with a short intro, notes, and warnings.


