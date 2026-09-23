# libusbip public API changes since v.0.9.8.0

The public API maintains strict C++17 compatibility as a baseline while providing cooperative C++20 features (e.g., `std::stop_token`) when compiled under C++20 or newer standards.

---

## 1. Summary of Public Header Status

| Header File | Status | Nature of Changes |
|---|---|---|
| [`remote.h`](file:///D:/usbip-win2/userspace/libusbip/remote.h) | **Modified** | **Breaking change**: removed APC-based cancellation; added Win32 `HANDLE` and C++20 `std::stop_token` cancellation overloads for [`connect`](file:///D:/usbip-win2/userspace/libusbip/remote.h#L66). |
| [`vhci.h`](file:///D:/usbip-win2/userspace/libusbip/vhci.h) | **Modified** | **New API**: added [`cancel_io`](file:///D:/usbip-win2/userspace/libusbip/vhci.h#L158) to cancel synchronous/asynchronous VHCI operations. |
| [`output.h`](file:///D:/usbip-win2/userspace/libusbip/output.h) | **Modified** | **Contract documentation**: clarified single-threaded initialization and callback thread-safety requirements for [`set_debug_output`](file:///D:/usbip-win2/userspace/libusbip/output.h#L26). |
| [`generic_handle.h`](file:///D:/usbip-win2/userspace/libusbip/generic_handle.h) | **Modified** | **Namespace cleanliness**: removed `using` directives injected into `namespace std` from [`struct hash`](file:///D:/usbip-win2/userspace/libusbip/generic_handle.h#L14). |
| [`dllspec.h`](file:///D:/usbip-win2/userspace/libusbip/dllspec.h) | *Unchanged* | No modifications. |
| [`format_message.h`](file:///D:/usbip-win2/userspace/libusbip/format_message.h) | *Unchanged* | No modifications. |
| [`generic_handle_ex.h`](file:///D:/usbip-win2/userspace/libusbip/generic_handle_ex.h) | *Unchanged* | No modifications. |
| [`persistent.h`](file:///D:/usbip-win2/userspace/libusbip/persistent.h) | *Unchanged* | No modifications. |
| [`resource.h`](file:///D:/usbip-win2/userspace/libusbip/resource.h) | *Unchanged* | No modifications. |
| [`win_handle.h`](file:///D:/usbip-win2/userspace/libusbip/win_handle.h) | *Unchanged* | No modifications. |
| [`win_socket.h`](file:///D:/usbip-win2/userspace/libusbip/win_socket.h) | *Unchanged* | No modifications. |

---

## 2. Detailed Breakdown by Header

### 2.1. [`remote.h`](file:///D:/usbip-win2/userspace/libusbip/remote.h)

#### A. Removed APIs (Breaking Changes)
The alertable-wait APC cancellation mechanism was completely removed:
- **Removed enum**:
  ```cpp
  enum connect_flags_t : unsigned long {
          CANCEL_BY_APC = 1
  };
  ```
- **Removed function overload**:
  ```cpp
  USBIP_API Socket connect(_In_ const char *hostname, _In_ const char *service, _In_ unsigned long options);
  ```
- **Rationale**: The previous model relied on alertable waits (`SleepEx`, `WaitForSingleObjectEx`). Any unrelated user APC dispatched to the calling thread caused premature cancellation of the connection attempt.

#### B. Added / Modified APIs
- **Defaulted Event-Based Cancellation Overload (C++17)**:
  Replaces the former 2-parameter signature with a defaulted 3rd parameter:
  ```cpp
  /**
   * The call is blocking.
   * @param hostname name or IP address of a host to connect to
   * @param service TCP/IP port number or symbolic name
   * @param cancel_event optional event handle to cancel the connection attempt
   * @return call GetLastError() if returned handle is invalid
   */
  USBIP_API Socket connect(
          _In_ const char *hostname,
          _In_ const char *service,
          _In_opt_ HANDLE cancel_event = HANDLE{});
  ```
  - Compatible with previous call sites using `connect(hostname, service)`.
  - Accepts an optional manual-reset or auto-reset Win32 event `HANDLE` to cancel both name resolution (`GetAddrInfoEx`) and socket connection (`WSAEventSelect` / `connect`).

- **C++20 `std::stop_token` Overload**:
  Available conditionally when compiled with C++20 or later (`#if __cplusplus >= 202002L`):
  ```cpp
  /**
   * The call is blocking.
   * @param hostname name or IP address of a host to connect to
   * @param service TCP/IP port number or symbolic name
   * @param stoken stop token to cancel the connection attempt
   * @return call GetLastError() if returned handle is invalid
   */
  inline Socket connect(
          _In_ const char *hostname,
          _In_ const char *service,
          _In_ std::stop_token stoken);
  ```
  - Automatically bridges `std::stop_token` to an internal Win32 event using `std::stop_callback`.
  - Sets `SetLastError(ERROR_CANCELLED)` if `stoken.stop_requested()` is already active prior to connect.

- **Header Dependencies**:
  - Added `#include "win_handle.h"`
  - Added `#include <functional>`
  - Added `#include <optional>` and `#include <stop_token>` under `#if __cplusplus >= 202002L`.

---

### 2.2. [`vhci.h`](file:///D:/usbip-win2/userspace/libusbip/vhci.h)

#### New Public Function: [`cancel_io`](file:///D:/usbip-win2/userspace/libusbip/vhci.h#L158)
```cpp
/**
 * Cancel pending synchronous or asynchronous I/O operations on the VHCI driver device.
 * @param dev handle of the driver device
 * @param overlapped optional pointer to the OVERLAPPED structure of a specific request to cancel,
 *                   or nullptr to cancel all pending requests on the handle
 * @return call GetLastError() if false is returned
 */
USBIP_API bool cancel_io(_In_ HANDLE dev, _In_opt_ OVERLAPPED *overlapped = nullptr) noexcept;
```
- **Purpose**: Provides a standard mechanism for consumers to cancel in-flight VHCI operations (such as long-running `read_device_state`, `attach`, or `detach` IOCTLs) on application exit or user interrupt.
- **Behavior**: Delegates to `CancelIoEx`.

---

### 2.3. [`output.h`](file:///D:/usbip-win2/userspace/libusbip/output.h)

#### Clarification of Concurrency Contract for [`set_debug_output`](file:///D:/usbip-win2/userspace/libusbip/output.h#L26)
```cpp
/**
 * Set a function if you want to get debug messages from the library.
 * Must be called during single-threaded initialization prior to invoking other
 * library functions. The callback itself must be thread-safe as debug messages
 * may be emitted concurrently from multiple worker threads.
 */
USBIP_API void set_debug_output(const output_func_type &f);
```
- **Changes**:
  - Converted from a basic C-style comment to formal Doxygen documentation.
  - Formally documents two critical usage rules:
    1. Caller must invoke [`set_debug_output`](file:///D:/usbip-win2/userspace/libusbip/output.h#L26) during single-threaded program initialization before invoking any other `libusbip` functions.
    2. The supplied callback must be reentrant and thread-safe, as logging messages can be produced simultaneously across multiple worker threads.

---

### 2.4. [`generic_handle.h`](file:///D:/usbip-win2/userspace/libusbip/generic_handle.h)

#### Removal of Namespace Pollution in `namespace std`
In the [`std::hash`](file:///D:/usbip-win2/userspace/libusbip/generic_handle.h#L14) template specialization:
- **Before**:
  ```cpp
  namespace std
  {
  using usbip::generic_handle;
  using usbip::swap;

  template<typename HandleTraits>
  struct hash<generic_handle<HandleTraits>> { ... };
  }
  ```
- **After**:
  ```cpp
  namespace std
  {
  template<typename HandleTraits>
  struct hash<usbip::generic_handle<HandleTraits>>
  {
          auto operator() (const usbip::generic_handle<HandleTraits> &h) const noexcept
          {
                  auto val = h.get();
                  hash<decltype(val)> f;
                  return f(val);
          }
  };
  }
  ```
- **Rationale**: Eliminates illegal and harmful namespace pollution (`using usbip::...` inside `namespace std`), preventing type lookup conflicts for downstream callers including standard library headers.

---

## 3. Migration Guide for SDK Consumers

1. **Migrating `connect()` Calls**:
   - If using the basic overload `connect(host, port)`: **No change required** (the third `cancel_event` argument defaults to `HANDLE{}`).
   - If using `connect(host, port, CANCEL_BY_APC)`:
     - Replace with an event handle:
       ```cpp
       HANDLE cancel_evt = CreateEvent(nullptr, TRUE, FALSE, nullptr);
       auto s = usbip::connect(host, port, cancel_evt);
       ```
     - Or, in C++20 projects, use a `std::stop_token`:
       ```cpp
       std::stop_source ssource;
       auto s = usbip::connect(host, port, ssource.get_token());
       ```
2. **Cancelling VHCI Operations**:
   - Use [`vhci::cancel_io(dev.get())`](file:///D:/usbip-win2/userspace/libusbip/vhci.h#L158) during shutdown or when aborting asynchronous monitoring loops instead of manually invoking Win32 handle APIs.
3. **Debug Logging Configuration**:
   - Ensure [`libusbip::set_debug_output()`](file:///D:/usbip-win2/userspace/libusbip/output.h#L26) is called in `main()` / `wmain()` before any asynchronous operations or threads are spawned.
