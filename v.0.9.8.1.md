# USBip v.0.9.8.1 Release Notes

---

## 1. libdrv

### Critical
- **WSK Socket Teardown Race Condition & Rundown Protection**:
  Replaced a custom atomic invocation counter and event wait with the Windows kernel [`EX_RUNDOWN_REF`](file:///D:/usbip-win2/drivers/libdrv/wsk_cpp.cpp#L77) rundown protection (`ExInitializeRundownProtection`, `ExAcquireRundownProtection`, `ExReleaseRundownProtection`, `ExWaitForRundownProtectionRelease`) in [`wsk_cpp.cpp`](file:///D:/usbip-win2/drivers/libdrv/wsk_cpp.cpp#L77). This eliminates race conditions between socket teardown/close and active socket transfer/event callbacks, preventing use-after-free conditions and kernel crashes during socket destruction.
- **Informational Status Code Misinterpretation in WSK Provider Capture**:
  Fixed status validation in [`GetProviderNPI`](file:///D:/usbip-win2/drivers/libdrv/wsk_cpp.cpp#L53) within [`wsk_cpp.cpp`](file:///D:/usbip-win2/drivers/libdrv/wsk_cpp.cpp#L53). `WskCaptureProviderNPI` returns `STATUS_TIMEOUT` (`0x00000102`) on timeout. Because `STATUS_TIMEOUT` has severity `01` (informational), the macro `NT_SUCCESS(STATUS_TIMEOUT)` evaluates to `TRUE`. The driver previously treated capture timeouts as success, attempting calls against an uncaptured provider dispatch table and risking null pointer dereferences. Changed to strictly check `status == STATUS_SUCCESS`.
- **Transfers with bare TransferBuffer at DISPATCH_LEVEL (#190)**:
  In [`Mdl::lock`](file:///D:/usbip-win2/drivers/libdrv/mdl_cpp.cpp#L98) ([`mdl_cpp.cpp`](file:///D:/usbip-win2/drivers/libdrv/mdl_cpp.cpp#L98)) and [`Mdl::prepare_paged`](file:///D:/usbip-win2/drivers/libdrv/mdl_cpp.h#L77) ([`mdl_cpp.h`](file:///D:/usbip-win2/drivers/libdrv/mdl_cpp.h#L77)), relaxed the assertion and SAL contract from `APC_LEVEL` to `_IRQL_requires_max_(DISPATCH_LEVEL)`. Per USB contract specifications and WDK guidelines, URB `TransferBuffer` pointers are contractually non-pageable (resident), making `MmProbeAndLockPages` valid up to `DISPATCH_LEVEL`.

### High
- **Audit and Fix NT_ERROR vs. !NT_SUCCESS Status Handling**:
  Audited all driver code to replace improper `NT_ERROR(status)` checks with `!NT_SUCCESS(status)` in [`wsk_cpp.cpp`](file:///D:/usbip-win2/drivers/libdrv/wsk_cpp.cpp#L346), [`pdu.cpp`](file:///D:/usbip-win2/drivers/libdrv/pdu.cpp#L80), and [`dbgcommon.cpp`](file:///D:/usbip-win2/drivers/libdrv/dbgcommon.cpp#L50). `NT_ERROR` only evaluates severity `11`, silently ignoring warning codes (severity `10`) such as `STATUS_BUFFER_OVERFLOW` (`0x80000005`) returned by string formatting routines and registry queries. In [`wsk::control_client`](file:///D:/usbip-win2/drivers/libdrv/wsk_cpp.cpp#L346) and [`wsk::control`](file:///D:/usbip-win2/drivers/libdrv/wsk_cpp.cpp#L358), allowed `STATUS_BUFFER_OVERFLOW` to update `OutputSize` with the required buffer size.
- **Select Configuration and Interface Descriptors Bounds Verification**:
  Added strict validation and bounds checks when allocating, cloning, and formatting [`_URB_SELECT_CONFIGURATION`](file:///D:/usbip-win2/drivers/libdrv/select.h#L25) and `_URB_SELECT_INTERFACE` requests in [`select_configuration`](file:///D:/usbip-win2/drivers/libdrv/select.cpp#L103) ([`select.cpp`](file:///D:/usbip-win2/drivers/libdrv/select.cpp#L103), [`select.h`](file:///D:/usbip-win2/drivers/libdrv/select.h#L25)), preventing out-of-bounds reads on truncated configuration descriptors.

### Medium
- **Removal of Legacy Concurrency Check Counters in WSK**:
  Removed unused debug counters and the `ConcurrencyCheck` helper in [`wsk_cpp.cpp`](file:///D:/usbip-win2/drivers/libdrv/wsk_cpp.cpp#L25).

---

## 2. ude_filter driver

### Critical
- **Bounded Retry for BusRelations Cloning to Prevent Unfiltered Child Starts**:
  Added [`usbip::clone_relations_retry`](file:///D:/usbip-win2/drivers/ude_filter/device.cpp#L162) in [`device.cpp`](file:///D:/usbip-win2/drivers/ude_filter/device.cpp#L162), [`device.h`](file:///D:/usbip-win2/drivers/ude_filter/device.h#L55), and [`pnp.cpp`](file:///D:/usbip-win2/drivers/ude_filter/pnp.cpp#L60). Retries cloning `DEVICE_RELATIONS` synchronously up to a bounded limit with delays at `PASSIVE_LEVEL`. Under transient memory pressure, a failure to clone `BusRelations` could cause child PDOs to start without their upper filter (FiDO) attached, completely bypassing filtering logic. Added detailed diagnostic logging for relation allocation and FiDO attachment failures.
- **URB Length Validation in Internal Device Control**:
  Implemented [`is_valid_urb_length`](file:///D:/usbip-win2/drivers/ude_filter/int_dev_ctrl.cpp#L35) in [`int_dev_ctrl.cpp`](file:///D:/usbip-win2/drivers/ude_filter/int_dev_ctrl.cpp#L35) for `IOCTL_INTERNAL_USB_SUBMIT_URB`. Rejects malformed requests for `URB_FUNCTION_SELECT_INTERFACE`, `URB_FUNCTION_SYNC_RESET_PIPE`, `URB_FUNCTION_SYNC_RESET_PIPE_AND_CLEAR_STALL`, and `URB_FUNCTION_SYNC_CLEAR_STALL` with `STATUS_INVALID_PARAMETER`, preventing buffer over-reads and out-of-bounds writes.

### High
- **Device Relations Integer Overflow Protection & Characteristics Inheritance**:
  Hardened [`SizeOf_DEVICE_RELATIONS`](file:///D:/usbip-win2/drivers/ude_filter/device.cpp#L123) in [`device.cpp`](file:///D:/usbip-win2/drivers/ude_filter/device.cpp#L123) against 32-bit integer overflows when calculating allocation sizes (`max_extra = (MAXULONG - sizeof(DEVICE_RELATIONS)) / sizeof(PDEVICE_OBJECT)`). In addition, properly propagated the `FILE_DEVICE_SECURE_OPEN` characteristic bit from the lower device object to the FiDO (`fido->Characteristics`), ensuring security descriptors are consistently enforced on file open requests.
- **Remove Lock Adoption in Asynchronous Request Completion**:
  Modernized internal device control IRP completion in [`request_complete`](file:///D:/usbip-win2/drivers/ude_filter/int_dev_ctrl.cpp#L70) ([`int_dev_ctrl.cpp`](file:///D:/usbip-win2/drivers/ude_filter/int_dev_ctrl.cpp#L70)) to adopt the remove lock ([`libdrv::remove_lock_guard`](file:///D:/usbip-win2/drivers/libdrv/remove_lock.h#L15)), guaranteeing safe lock release on scope exit and eliminating potential remove lock leaks or premature device teardowns during asynchronous completion.
- **Audit and Fix NTSTATUS Warning Handling**:
  Replaced improper `NT_ERROR` checks with `!NT_SUCCESS` across PnP dispatch ([`pnp.cpp`](file:///D:/usbip-win2/drivers/ude_filter/pnp.cpp#L72)), internal control ([`int_dev_ctrl.cpp`](file:///D:/usbip-win2/drivers/ude_filter/int_dev_ctrl.cpp#L170)), and interface queries ([`query_interface.cpp`](file:///D:/usbip-win2/drivers/ude_filter/query_interface.cpp#L40)).

### Medium
- **Null URB Pointer Guard**:
  Added null checks for URB pointers extracted from incoming IRPs in [`int_dev_ctrl.cpp`](file:///D:/usbip-win2/drivers/ude_filter/int_dev_ctrl.cpp#L140), safely completing requests with `STATUS_INVALID_PARAMETER` instead of crashing on invalid submissions.
- **Parent Remove Lock Synchronization on Child Device Creation**:
  Acquired and released the parent filter's remove lock (`IoAcquireRemoveLock` / `IoReleaseRemoveLock`) while adding child filter device objects in [`device.cpp`](file:///D:/usbip-win2/drivers/ude_filter/device.cpp#L75), ensuring the parent is not torn down concurrently during child attachment.

---

## 3. UDE driver

### Critical
- **Fresh Work Item per Attach Attempt Phase**:
  Fixed a concurrency race in [`vhci_ioctl.cpp`](file:///D:/usbip-win2/drivers/ude/vhci_ioctl.cpp#L180). Previously, reusing a single work item allowed address-resolution and socket connection callbacks to overlap; a departing callback could clear the thread marker while its successor was running, causing deletion to block waiting on that successor. Moved request and allocation ownership to a fresh work item for each connection attempt while holding the extended context reference until predecessor completion.
- **Strict Multi-String and Semantic Validation for Persistent Devices**:
  Added [`validate_persistent_devices`](file:///D:/usbip-win2/drivers/ude/persistent.cpp#L641) in [`persistent.cpp`](file:///D:/usbip-win2/drivers/ude/persistent.cpp#L641), [`persistent.h`](file:///D:/usbip-win2/drivers/ude/persistent.h#L28), and [`vhci_ioctl.cpp`](file:///D:/usbip-win2/drivers/ude/vhci_ioctl.cpp#L315) for `IOCTL_USBIP_VHCI_SET_PERSISTENT`. Enforces wide-character alignment, 64 KB maximum buffer limit, null and double-null termination, device count bounding by controller port capacity (`ctx.devices_cnt`), and full semantic parsing of each entry (`parse_device_str` and `fill_location`). Rejects malformed or hostile input with `STATUS_INVALID_PARAMETER` before modifying the HKLM registry.
- **Transfer Failures with bare TransferBuffer at DISPATCH_LEVEL (#190)**:
  In [`make_transfer_buffer_mdl`](file:///D:/usbip-win2/drivers/ude/network.cpp#L104) ([`network.cpp`](file:///D:/usbip-win2/drivers/ude/network.cpp#L104)), removed the `KeGetCurrentIrql() > APC_LEVEL` check that returned `STATUS_MUTANT_NOT_OWNED` when processing URBs with bare `TransferBuffer` at `DISPATCH_LEVEL`.

### High
- **URB Completion Byte Accounting, IRQL Contracts, and 64-bit Counter**:
  Added missing `UdecxUrbSetBytesCompleted` calls in [`ret_submit_urb`](file:///D:/usbip-win2/drivers/ude/wsk_receive.cpp#L403) ([`wsk_receive.cpp`](file:///D:/usbip-win2/drivers/ude/wsk_receive.cpp#L403)) and [`fill_usb_device_serial`](file:///D:/usbip-win2/drivers/ude/device_ioctl.cpp#L215) ([`device_ioctl.cpp`](file:///D:/usbip-win2/drivers/ude/device_ioctl.cpp#L215)), ensuring the USB stack accurately receives the count of transferred bytes. Corrected IRQL annotations and paging rules in [`context.cpp`](file:///D:/usbip-win2/drivers/ude/context.cpp#L35), and expanded `sent_requests` to `LONG64` using `InterlockedIncrement64` in [`context.h`](file:///D:/usbip-win2/drivers/ude/context.h#L45) to prevent 32-bit counter overflow under sustained network traffic.
- **Severing Chained MDL Next Pointers to Prevent Double-Free/Corruption**:
  Introduced and integrated [`clear_mdl_next`](file:///D:/usbip-win2/drivers/ude/wsk_context.h#L50) in [`wsk_context.h`](file:///D:/usbip-win2/drivers/ude/wsk_context.h#L50), [`wsk_context.cpp`](file:///D:/usbip-win2/drivers/ude/wsk_context.cpp#L40), and [`wsk_receive_irp.cpp`](file:///D:/usbip-win2/drivers/ude/wsk_receive_irp.cpp#L75) to explicitly unchain all MDL pointers (`mdl_hdr`, `mdl_buf`, `mdl_buf_tail`, `mdl_isoc`), avoiding memory corruption, invalid page unlocking, and double-free hazards when freeing compound MDL chains.
- **Ground-Truth State Replay for Newly Connected Subscribers**:
  Implemented [`replay_plugged_devices`](file:///D:/usbip-win2/drivers/ude/vhci.cpp#L1112) in [`vhci.cpp`](file:///D:/usbip-win2/drivers/ude/vhci.cpp#L1112), [`vhci.h`](file:///D:/usbip-win2/drivers/ude/vhci.h#L35), and [`vhci_ioctl.cpp`](file:///D:/usbip-win2/drivers/ude/vhci_ioctl.cpp#L280) to inject `state::plugged` events for all currently active imported devices on a client's initial `device_read` IOCTL, preventing race conditions where newly launched userspace managers or GUIs missed previously attached devices.
- **Dynamic Event Queue Sizing and Redundant Event Sweeping with Location Hash**:
  Replaced fixed event buffer limits with dynamic sizing ([`get_max_events`](file:///D:/usbip-win2/drivers/ude/vhci.cpp#L876)), allocating 4 events per port with a 64-event floor in [`vhci.cpp`](file:///D:/usbip-win2/drivers/ude/vhci.cpp#L876). Implemented [`sweep_redundant_events`](file:///D:/usbip-win2/drivers/ude/vhci.cpp#L841) to purge obsolete state events when capacity is reached, and added driver-computed `location_hash` to [`imported_device_location`](file:///D:/usbip-win2/include/usbip/vhci.h#L68) in [`vhci.h`](file:///D:/usbip-win2/include/usbip/vhci.h#L68) to replace costly string parsing with $O(1)$ integer comparisons.
- **Audit and Correction of NTSTATUS Checks**:
  Replaced `NT_ERROR` with `!NT_SUCCESS` across VHCI IOCTLs and registry operations in [`persistent.cpp`](file:///D:/usbip-win2/drivers/ude/persistent.cpp#L85) and [`vhci_ioctl.cpp`](file:///D:/usbip-win2/drivers/ude/vhci_ioctl.cpp#L160), and asserted `status == STATUS_SUCCESS` for `WdfRequestUnmarkCancelable` in [`request_list.cpp`](file:///D:/usbip-win2/drivers/ude/request_list.cpp#L45).

### Medium
- **Documentation of Device ACL and IOCTL Security Boundaries**:
  Added extensive security documentation in [`vhci.cpp`](file:///D:/usbip-win2/drivers/ude/vhci.cpp#L60) and [`vhci_ioctl.cpp`](file:///D:/usbip-win2/drivers/ude/vhci_ioctl.cpp#L35) analyzing VHCI device ACL trade-offs (World RW access), Server-Side Request Forgery (SSRF) risks via kernel-mode outbound sockets (`plugin_hardware`), and HKLM persistence security boundaries.
- **Ring Buffer Optimization**:
  Removed redundant `peek_hdr` logic and streamlined ring buffer access in [`ring_buffer.h`](file:///D:/usbip-win2/drivers/ude/ring_buffer.h#L25) and [`ring_buffer.cpp`](file:///D:/usbip-win2/drivers/ude/ring_buffer.cpp#L35).

---

## 4. libusbip

### Critical
- **Overlapped DNS Resolution Cancellation Stack and Handle Hazard Fix**:
  Fixed a critical stack corruption and handle lifetime bug in [`wait_for_resolve`](file:///D:/usbip-win2/userspace/libusbip/src/remote.cpp#L321) ([`remote.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/remote.cpp#L321)). If `GetAddrInfoExCancel()` returned an error or completed asynchronously, the function previously exited while the Windows networking subsystem still held pointers to the stack-allocated `OVERLAPPED` structure. Fixed by unconditionally waiting on `ovlp.hEvent` and calling `GetAddrInfoExOverlappedResult(&ovlp)` upon cancellation before stack unwinding.
- **Unified Asynchronous Cancellation API**:
  Designed and introduced a comprehensive cancellation architecture across [`remote.h`](file:///D:/usbip-win2/userspace/libusbip/remote.h#L45), [`remote.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/remote.cpp#L130), [`vhci.h`](file:///D:/usbip-win2/userspace/libusbip/vhci.h#L25), and [`vhci.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/vhci.cpp#L50). Allows non-blocking interruption of hostname resolution, socket connection attempts, import queries, and VHCI device I/O via cancellation tokens and native Win32 event handles without thread or resource leakage.

### High
- **Modern Error Propagation via `std::expected` and Clean `SetLastError` Boundary**:
  Overhauled networking error handling to use `std::expected<T, DWORD>` internally in [`do_connect`](file:///D:/usbip-win2/userspace/libusbip/src/remote.cpp#L415) ([`remote.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/remote.cpp#L415)), [`win_socket.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/win_socket.cpp#L30), and [`last_error.h`](file:///D:/usbip-win2/userspace/libusbip/src/last_error.h#L25). Win32 `SetLastError()` is now invoked strictly at the public API boundary and only upon failure after resource cleanup is complete, guaranteeing that `GetLastError()` remains unpolluted on success and error codes are not overwritten during intermediate socket closes.
- **Buffer Bounds and Integer Overflow Guards in Device Enumeration**:
  Added a hard cap (`max_devices = 1024`) and retry bounds to [`get_imported_devices`](file:///D:/usbip-win2/userspace/libusbip/src/vhci.cpp#L284) ([`vhci.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/vhci.cpp#L284)) and `get_persistent_devices` ([`persistent.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/persistent.cpp#L80)) to prevent unbounded heap allocations and signed integer overflow when the driver returns repetitive `ERROR_INSUFFICIENT_BUFFER`. In `attach()`, immediate failure is returned if `BytesReturned != outlen`.
- **String Conversion Boundary and MULTI_SZ Safety**:
  Prevented `ERROR_INVALID_PARAMETER` from `MultiByteToWideChar` / `WideCharToMultiByte` by returning empty strings immediately on empty input in [`utf8_to_wchar`](file:///D:/usbip-win2/userspace/libusbip/src/strconv.cpp#L12) ([`strconv.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/strconv.cpp#L12), [`strconv.h`](file:///D:/usbip-win2/userspace/libusbip/src/strconv.h#L20)). Ensured [`make_multi_sz`](file:///D:/usbip-win2/userspace/libusbip/src/strconv.cpp#L108) outputs a valid double null-terminated string (`\0\0`) on empty collections. Fixed `VerQueryValue` in [`file_ver.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/file_ver.cpp#L45) to return `nullptr` instead of throwing on missing version entries.

### Medium
- **USB ID Database Parser Performance and Safety Overhaul**:
  Redesigned the [`UsbIds`](file:///D:/usbip-win2/userspace/libusbip/src/usb_ids.h#L56) database parser with string views, documented explicit buffer lifetime contracts, and streamlined binary search lookups for vendor, product, and class IDs in [`usb_ids.h`](file:///D:/usbip-win2/userspace/libusbip/src/usb_ids.h#L56) and [`usb_ids.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/usb_ids.cpp#L1).
- **Winsock Initialization and Network Edge Case Fixes**:
  Verified Winsock version negotiation bytes in `init_wsa()` ([`win_socket.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/win_socket.cpp#L25)), handled missing `FD_CONNECT` notification flags in Release builds on fast loopback interfaces in [`remote.cpp`](file:///D:/usbip-win2/userspace/libusbip/src/remote.cpp#L370), and resolved strict-aliasing issues in `enum_exportable_devices`.
- **Public C++17 API Verification**:
  Updated compile-time validation test cases in [`libusbip_check/main.cpp`](file:///D:/usbip-win2/userspace/libusbip_check/main.cpp#L1) to verify C++17 API compatibility of the new cancellation interfaces for external consumers.

---

## 5. usbip utility

### High
- **Signal Handler Crash Fix and Lifecycle Guard in `ctrl_c_guard`**:
  Cached the `std::stop_token` internally in [`ctrl_c_guard`](file:///D:/usbip-win2/userspace/usbip/ctrl_c_guard.h#L25) ([`ctrl_c_guard.h`](file:///D:/usbip-win2/userspace/usbip/ctrl_c_guard.h#L25), [`ctrl_c_guard.cpp`](file:///D:/usbip-win2/userspace/usbip/ctrl_c_guard.cpp#L20)) to prevent null pointer dereferences and crashes when Ctrl+C is received during or after token transitions. Documented and asserted single-instance invariants to eliminate concurrent or nested console handler conflicts.
- **Graceful Cancellation Support Across CLI Commands**:
  Integrated [`ctrl_c_guard`](file:///D:/usbip-win2/userspace/usbip/ctrl_c_guard.h#L25) into `attach` ([`attach.cpp`](file:///D:/usbip-win2/userspace/usbip/attach.cpp#L45)), `detach` ([`detach.cpp`](file:///D:/usbip-win2/userspace/usbip/detach.cpp#L35)), and `list` ([`list.cpp`](file:///D:/usbip-win2/userspace/usbip/list.cpp#L35)), enabling responsive cancellation of long-running network requests and VHCI operations without corrupting driver or socket state.

### Medium
- **Replacement of `spdlog` with Zero-Dependency C++23 Print Logger**:
  Dropped the external `spdlog` vcpkg dependency, replacing it with a clean, header-only C++23 logging implementation in [`usbip::log`](file:///D:/usbip-win2/userspace/usbip/log.h#L16) ([`log.h`](file:///D:/usbip-win2/userspace/usbip/log.h#L16), [`usbip.vcxproj`](file:///D:/usbip-win2/userspace/usbip/usbip.vcxproj#L45)) based on `std::print` / `std::println`, significantly reducing build overhead and package footprint.
- **CLI Parser Usability and Cleanups**:
  Removed `always_capture_default()` in [`usbip.cpp`](file:///D:/usbip-win2/userspace/usbip/usbip.cpp#L85) to fix misleading `[{}]` and `[-1]` defaults in CLI `--help` output, migrated mutable static argument structures to `std::make_shared`, provided non-empty fallback validation messages in `serial_validator`, and improved socket status reporting on `detach -a closeonly` ([`strings.cpp`](file:///D:/usbip-win2/userspace/usbip/strings.cpp#L35)).

---

## 6. GUI (wusbip)

### High
- **Preservation of Persistent Devices on Disconnect and Failed Attach**:
  Added a check for `!is_checked(dev, COL_PERSISTENT)` on `state::disconnected` before calling `remove_device(dev)` in [`wusbip.cpp`](file:///D:/usbip-win2/userspace/wusbip/wusbip.cpp#L125). Previously, when an attach attempt failed or a device disconnected, the GUI inadvertently purged persistent devices from the tree list instead of retaining them.
- **Worker Thread Safety and Deterministic Shutdown via `std::jthread`**:
  Migrated background monitoring threads to `std::jthread` (`m_read_thread`) in [`wusbip.h`](file:///D:/usbip-win2/userspace/wusbip/wusbip.h#L60) and [`wusbip.cpp`](file:///D:/usbip-win2/userspace/wusbip/wusbip.cpp#L95), guaranteeing scoped cancellation and joining on window destruction, and explicitly cancelling pending I/O via `vhci::cancel_io` to prevent hung UI shutdowns.

### Medium
- **UI Update Locking and Startup Toast Suppression**:
  Used `wxWindowUpdateLocker` during mass device tree refreshes to eliminate visual flickering, and introduced a 2-second startup grace period (`m_start_time`) in [`wusbip.cpp`](file:///D:/usbip-win2/userspace/wusbip/wusbip.cpp#L145) to suppress spurious balloon notifications during initial tree synchronization.

---

## 7. devnode utility

### High
- **Infinite Loop Prevention in Device Property Retrieval**:
  Added bounded retry count (`max_attempts = 3`) and buffer growth verification (`actual > prop.size()`) in [`get_device_property`](file:///D:/usbip-win2/userspace/devnode/main.cpp#L161) ([`main.cpp`](file:///D:/usbip-win2/userspace/devnode/main.cpp#L161)). Prevents an infinite loop if `SetupDiGetDeviceProperty` repeatedly returns `ERROR_INSUFFICIENT_BUFFER` without reporting an increased required size.
- **Resilient Driver Installation on Non-Fatal Property Query Failures**:
  Made failures in `SetupDiGetDeviceInstallParams` non-fatal in [`install_devnode_and_driver`](file:///D:/usbip-win2/userspace/devnode/main.cpp#L232) ([`main.cpp`](file:///D:/usbip-win2/userspace/devnode/main.cpp#L232)), allowing driver installation to proceed even if querying optional reboot flags fails.
- **Null Pointer Dereference Guard in Error Logging**:
  Guarded the `str` pointer in [`errmsg`](file:///D:/usbip-win2/userspace/devnode/main.cpp#L81) ([`main.cpp`](file:///D:/usbip-win2/userspace/devnode/main.cpp#L81)) (`if (str && *str)`) to prevent crashing on null strings, and formatted error messages directly using `format_message()`.

### Medium
- **Deprecation Fix via `PathMatchSpecEx`**:
  Replaced the deprecated `PathMatchSpec` API with `PathMatchSpecEx(..., PMSF_NORMAL)` in [`main.cpp`](file:///D:/usbip-win2/userspace/devnode/main.cpp#L303).
- **Enhanced Diagnostics and Argument Management**:
  Reported the specific device instance ID when `DiUninstallDevice()` fails in [`main.cpp`](file:///D:/usbip-win2/userspace/devnode/main.cpp#L320), eliminated `always_capture_default()` to fix CLI help text formatting, and migrated CLI argument structures to `std::make_shared`.

---

## 8. Installer

### High
- **Elimination of Third-Party Binary DLL (`UninsIS.dll`)**:
  Removed the precompiled binary dependency [`UninsIS.dll`](file:///D:/usbip-win2/userspace/innosetup/UninsIS.dll). Re-implemented all previous uninstallation management, process checks, and cleanup natively using Inno Setup Pascal Script in [`setup.iss`](file:///D:/usbip-win2/userspace/innosetup/setup.iss#L1), eliminating binary supply-chain risks.
- **Unquoted Uninstaller Path Parsing and Directory Spoofing Mitigation**:
  Hardened previous uninstaller path resolution in [`GetInstalledUninstallString`](file:///D:/usbip-win2/userspace/innosetup/setup.iss#L433) ([`setup.iss`](file:///D:/usbip-win2/userspace/innosetup/setup.iss#L433)). For unquoted registry paths with command arguments, searches backward for `.exe` and verifies file existence to prevent misidentifying directories containing `.exe` as executables or launching unauthorized executables.
- **Thorough Dual-Pass Driver Removal**:
  Implemented a sequential dual-pass uninstallation mechanism using `pnputil` in [`setup.iss`](file:///D:/usbip-win2/userspace/innosetup/setup.iss#L260) to query both registry entries and OEM driver files, ensuring that stale driver store packages and test certificates are completely removed.

### Medium
- **Silent Upgrade Execution and Dialog Suppression**:
  Passed `/VERYSILENT /NORESTART /SUPPRESSMSGBOXES` to child uninstaller instances and added bounded polling loops with sleep intervals in [`setup.iss`](file:///D:/usbip-win2/userspace/innosetup/setup.iss#L460) to ensure old uninstaller files are removed before installing updated binaries.
- **Native Test-Signing Verification**:
  Verified kernel test signing using `NtQuerySystemInformation(SystemCodeIntegrityInformation)` and alerted users if test-signed drivers are not enabled in [`setup.iss`](file:///D:/usbip-win2/userspace/innosetup/setup.iss#L210).
- **Native Task Scheduler COM Automation**:
  Replaced external static XML task templates with native COM automation (`Schedule.Service`) in [`setup.iss`](file:///D:/usbip-win2/userspace/innosetup/setup.iss#L165), correctly configuring multiple instance policies (`MultipleInstances := 2`).
