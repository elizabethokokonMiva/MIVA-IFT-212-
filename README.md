function detect_raw_hazard(decoded_instr):

    # Get source registers
    src_regs = []

    if decoded_instr.src1 is not None:
        src_regs.append(decoded_instr.src1)

    if decoded_instr.src2 is not None:
        src_regs.append(decoded_instr.src2)

    # Check ID/EX (EX stage)
    if ID_EX.valid and ID_EX.dest_reg in src_regs:
        return True

    # Check EX/MEM (MEM stage)
    if EX_MEM.valid and EX_MEM.dest_reg in src_regs:
        return True

    # Check MEM/WB (WB stage)
    if MEM_WB.valid and MEM_WB.dest_reg in src_regs:
        return True

    return False
