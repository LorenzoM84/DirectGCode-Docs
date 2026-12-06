# DirectGCode Cloud · Technical knowledge base

**Documented version: 0.3.70**

For guidance on a specific workstation, check the installed version.

## Contents

- DG-01 · Purpose and audience
- DG-02 · File formats
- DG-03 · Requirements
- DG-04 · Installation and sign-in
- DG-05 · Trial
- DG-06 · Workflow
- DG-07 · CNC compatibility
- DG-08 · Inputs
- DG-09 · Outputs
- DG-10 · Machining operations and examples
- DG-11 · Preview, simulation and review
- DG-12 · Common issues
- DG-13 · Information for support
- DG-14 · FAQ

## DG-01 · Purpose and audience

DirectGCode Cloud is a CAM application for CNC operators, programmers and shop-floor technicians. It lets you set up milling operations from a CAD model, review the toolpath and generate a FANUC ISO program (G-code) with the postprocessor in your machine profile. An operator must verify and approve the program and setup before running it on the machine.

## DG-02 · File formats

The CAD format documented for this workflow is STEP, using **.step** and **.stp** file extensions. The CNC output is an ISO program (G-code) for the selected machine profile. To check another format, provide the file extension and the name and version of the exporting software, if known. A synthetic part can serve as a reference.

## DG-03 · Requirements

You need a Windows x64 PC, an internet connection and an enabled DirectGCode account. You can create or import a machine profile. Use a profile with the appropriate postprocessor for the target machine when generating the program.

## DG-04 · Installation and sign-in

1. Open your DirectGCode account on the Windows x64 PC you will use.
2. Follow the instructions to download the official MSI installer. Run the MSI and open DirectGCode.
3. Once access is enabled, sign in with the same email address you verified on the site and the individual access key sent separately. Use the key only on official DirectGCode screens that require it.

## DG-05 · Trial

In the Trial section of the site, verify a personal or work email address you control and request access. Installation instructions arrive by email. The trial lasts **15 days from the time access is enabled**. A “Pending” status means that your request has been recorded and is awaiting activation.

## DG-06 · Workflow

1. Select the target machine profile and open the STEP model. Check the units and orientation.
2. Select the faces or geometry to machine and arrange the operations available to the profile.
3. Check work zero, dimensions, stock, workholding and tooling. Confirm the setup where prompted.
4. Generate and review the toolpath and program. Export the ISO program using the profile’s postprocessor.
5. Compare the exported program with the actual setup. An operator must verify and approve it under shop procedures before running it on the machine.

## DG-07 · CNC compatibility

- **3-axis milling.** The documented workflow generates ISO programs with the FANUC postprocessor. Operational compatibility depends on the control model, installed options and qualification on the specific machine.
- **Indexed 3+1 milling.** With a qualified machine profile, the FANUC program can include A-axis positioning. The part is indexed to the selected angle, then the face is machined with the XYZ axes.
- **Continuous A-axis motion.** The documented workflow is limited to simulation of cylindrical toolpaths.
- **Transfer and read-back.** FOCAS2 is available for compatible FANUC 0i milling controls when the feature is enabled. Verify compatibility and setup on the target machine. Transfer requires simulation and confirmation of the current program and setup.
- **Other controls or machines.** To assess compatibility, provide the make, model, control series or version, relevant options and axis layout. A specific combination requires a dedicated test.

## DG-08 · Inputs

In addition to the STEP model, prepare the machine profile, units, orientation, work zero, stock and workholding. For the selected operations, verify dimensions, applicable tools and offsets, spindle speeds and feeds for the setup. STEP Setup shows the model coordinates of the point that becomes XYZ zero in the program. Compare it with the intended work zero on the machine.

## DG-09 · Outputs

You can review the model and available toolpaths, inspect the generated program and export it as an ISO program (G-code) using the profile’s FANUC postprocessor. Compare the exported program with the selected machining sequence and the actual setup.

## DG-10 · Machining operations and examples

The documented STEP workflow covers examples of facing, pocket machining, machining central openings and drilling. 2.5D roughing can use trochoidal toolpaths on pockets and slots where the geometry and tooling are compatible. The STEP workflow can recognise pocket floors with holes beneath them. In version 0.3.70, STEP review lets you select the walls to finish, set separate roughing and finishing stock allowances, and confirm cutter radius compensation where available. Check which operations are available for the model and profile before generating the program.

These synthetic examples illustrate the operations you can review.

- **Mounting plate.** Review the toolpath on a flat pocket floor and the sequence for four through holes.
- **Flange.** Review the toolpath for the central opening and the circular pattern of through holes.
- **Two-level bracket.** Review the top facing operation and two holes. Check any slot shown in the model as a separate operation.

## DG-11 · Preview, simulation and review

Compare the toolpath preview with the model, work zero and operation order. In simulation, check entry moves, retracts, rapid moves and possible interference in the modelled setup. For an indexed 3+1 operation, also check orientation, rotation and axis travel on the qualified profile. For STEP pockets, the review shows the clearance beyond the stock edge at verified openings and flags when the clearing path stays inside the pocket. For operations using cutter radius compensation, check the D offset in the machine profile. The preview shows the path in the setup represented on screen. Checking it on the machine and approving the program remain the operator’s responsibility.

In the CNC workspace, simulation confirmation applies to the current program and setup. If either changes, review and confirm again before any transfer. Before use on the machine, the operator must verify and approve the program, tools, offsets, dimensions, work zero and workholding under shop procedures.

## DG-12 · Common issues

| Symptom | First check |
| --- | --- |
| The email verification code is missing or has expired. | Check your spam folder. If the code has expired, request a new one. |
| Sign-in fails in the app. | Check the verified email address, current key and connection. If the session has expired, sign in again. Contact support if the key is missing or access is suspended. |
| The STEP model opens in the wrong orientation or with unexpected dimensions. | Check the model units, orientation and references against the setup. |
| An operation is missing or the program fails to generate. | Read the message. Check the selected operation, geometry, profile, tool and required setup information. |
| The preview or confirmation no longer matches the job. | Check the program version and setup. If either has changed, repeat the review and confirmation before transferring. |

## DG-13 · Information for support

Provide your DirectGCode version, the step at which the issue occurs, steps to reproduce it, the expected result and what happened. Include the exact message after removing any confidential details. For installation and sign-in issues, include your Windows version and account status. For CAD/CAM issues, include the file extension, units, operation type and a short description of a synthetic part. For CNC issues, add the machine and control models, relevant options and axis layout, if known.

Keep access keys, verification codes, passwords, customer files and complete programs private. For technical support, email **info@directgcode.com**.

## DG-14 · FAQ

### FAQ-01 · Which file should I start with?

Use a STEP file with the .step or .stp extension. After opening it, check the units, orientation and references.

### FAQ-02 · Will it work on my control?

The documented ISO workflow uses a FANUC postprocessor. Provide the control model and options, the machine model and the axis layout. Confirming compatibility requires a test on the specific machine.

### FAQ-03 · When does the trial start?

The 15 days start when access is enabled. A “Pending” status means that activation is still outstanding.

### FAQ-04 · Can I run the program as soon as I have simulated it?

The operator must verify and approve the program and the actual setup before running it on the machine. If the program or setup changes, repeat the review and confirmation before any transfer.

### FAQ-05 · Who can help with sales enquiries?

Contact the sales assistant if available. To get in touch directly, use **info@directgcode.com** for the software and **b2b@directgcode.com** for OEM and CNC integration enquiries.
