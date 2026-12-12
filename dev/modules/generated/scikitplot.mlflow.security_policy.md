# security\_policy[#](#security-policy "Link to this heading")

scikitplot.mlflow.security\_policy(**policy**)[[source]](https://github.com/scikit-plots/scikit-plots/blob/a49dcf89/scikitplot/mlflow/_security.py#L826)[#](#scikitplot.mlflow.security_policy "Link to this definition")
:   Temporarily activate a [`SecurityPolicy`](scikitplot.mlflow.SecurityPolicy.html#scikitplot.mlflow.SecurityPolicy "scikitplot.mlflow.SecurityPolicy") for a context block.

    Parameters:
    :   ****policy****SecurityPolicy or None
        :   Policy to activate. Pass `None` to disable enforcement within the block.

    Yields:
    :   None

    Raises:
    :   TypeError
        :   If **policy** is not a [`SecurityPolicy`](scikitplot.mlflow.SecurityPolicy.html#scikitplot.mlflow.SecurityPolicy "scikitplot.mlflow.SecurityPolicy") or `None` (nothing
            changes).

    Parameters:
    :   ****policy**** ([**SecurityPolicy**](scikitplot.mlflow.SecurityPolicy.html#scikitplot.mlflow.SecurityPolicy "scikitplot.mlflow.SecurityPolicy") **|** **None**)

    Return type:
    :   Iterator[None]

    > **See also**
    > [`set_security_policy`](scikitplot.mlflow.set_security_policy.html#scikitplot.mlflow.set_security_policy "scikitplot.mlflow.set_security_policy")
    :   Set the active policy globally.

    Notes

    ****User notes.**** The policy applies to the calling thread or asyncio task
    only, until the block exits (also on an exception): another thread’s
    block, and another thread’s `security_policy(None)` in particular, never
    changes it. Work handed to a new thread or a thread pool from inside the
    block sees the process-wide policy ([`set_security_policy`](scikitplot.mlflow.set_security_policy.html#scikitplot.mlflow.set_security_policy "scikitplot.mlflow.set_security_policy")), not the
    block’s; run it with `contextvars.copy_context().run` to carry the block
    along, or set the policy process-wide.

    ****Developer notes.**** Backed by a [`contextvars.ContextVar`](https://docs.python.org/3/library/contextvars.html#contextvars.ContextVar "(in Python v3.15)"); exit
    resets with the token from entry, so blocks nest and interleave exactly.
    It used to swap the process-wide policy, which let one thread’s block
    disable or leak into another’s (a `security_policy(None)` block switched
    enforcement off for every thread while it was open).

    Examples

    Try it in your browser!
    ```
    >>> from scikitplot.mlflow._security import DEFAULT_SECURITY_POLICY, security_policy
    >>> with security_policy(DEFAULT_SECURITY_POLICY):
    ...     pass  # session() calls here are guarded

    ```
    Go BackOpen In Tab