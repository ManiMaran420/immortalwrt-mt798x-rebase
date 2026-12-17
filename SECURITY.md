# Security policy

Keep this MT798x fork rebased on a currently supported OpenWrt/ImmortalWrt release, independently assess vendor kernel changes, and use only reviewed package feeds. Legacy 21.02 and 24.10 branches are unsupported upstream and are reference-only. Do not expose LuCI/SSH to WAN; use unique credentials and restrict management. USB mountpoint creation must not grant world-write permissions; mounted filesystems still require appropriate permissions and ownership. Report issues privately; redact SIM/device identifiers, network logs, keys, configuration and customer information.
