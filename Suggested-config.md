        # needed for 2 node configuration
        CONFIG_NR_CPUS=256

        # our boards are multi-socket
        CONFIG_NUMA=y

        # scheduler support for multi-threaded cores
        CONFIG_SCHED_SMT=y

        # suggested for some workloads
        CONFIG_ARM64_64K_PAGES=y

        # ACPI based MMC/SD interface
        CONFIG_MMC_SDHCI_ACPI=y

        # GPIO block
        CONFIG_GPIO_XLP=y

        # I2C block
        CONFIG_I2C_XLP9XX=y

        # SPI block
        CONFIG_SPI_XLP=y

        # 8.1 features
        CONFIG_ARM64_LSE_ATOMICS=y
        CONFIG_ARM64_VHE=y

        # Hardware blocks in SoC (these are already in defconfig, but worth noting)
        CONFIG_ARCH_THUNDER2=y
        CONFIG_ARM_GIC_V3=y
        CONFIG_ARM_GIC_V3_ITS=y
        CONFIG_ARM_SMMU_V3=y
        CONFIG_SERIAL_AMBA_PL011=y
        CONFIG_ARM_PMU_ACPI=y

        # Some other tuning
        CONFIG_HZ=100
        CONFIG_ARM64_VA_BITS=48
        # CONFIG_PREEMPT ?
        # CONFIG_TRANSPARENT_HUGEPAGE_MADVISE ?
