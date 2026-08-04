# Proposed UX Enhancement: Add Retry Action to Error SnackBar

## Context
In `screens/new_chat_screen.dart`, when `_startThread` fails, it currently shows a basic `SnackBar` with the message "Failed to create chat" and no action.

Based on `.Jules/palette.md`:
"In the Zubia app, `SnackBar` error messages for transient async operations (e.g., network failures like 'Failed to create chat') should include an actionable `SnackBarAction` (e.g., 'RETRY') to allow users to quickly recover without feeling stuck."

Also:
"In Flutter, when adding a `SnackBarAction` (which utilizes an `onPressed` callback that captures local scope) to a `SnackBar`, the `SnackBar` itself cannot be instantiated with the `const` modifier. Remove `const` from the `SnackBar` and apply it to its inner stateless children (e.g., `content: const Text(...)`) instead."

## Proposed Plan
1. Use `replace_with_git_merge_diff` to modify `lib/screens/new_chat_screen.dart`. Change the `SnackBar` to include an action that calls `_startThread(otherUserId, otherUserName)`. Wait, `_startThread` takes `otherUserId` and `otherUserName`. So inside `_startThread`, if it fails, how do we retry? We can use the passed parameters!

Let's look at `_startThread` again:
```dart
  Future<void> _startThread(String otherUserId, String otherUserName) async {
    if (_isStarting) return;

    final state = context.read<AppState>();
    setState(() => _isStarting = true);

    final threadId = await state.createThreadWithUser(otherUserId);
    if (threadId != null && mounted) {
      state.joinThread(threadId, otherUserName);
      context.go('/chat');
    } else if (mounted) {
      setState(() => _isStarting = false);
      ScaffoldMessenger.of(
        context,
      ).showSnackBar(SnackBar(
        content: const Text('Failed to create chat'),
        action: SnackBarAction(
          label: 'RETRY',
          onPressed: () => _startThread(otherUserId, otherUserName),
        ),
      ));
    }
  }
```

Wait, `_startThread` signature is:
`Future<void> _startThread(String otherUserId, String otherUserName) async`

Yes, I can easily add the `action` and remove `const` from `SnackBar`.

Let's check if there are other places where `SnackBar` is used for transient async operations that fail.

2. Add a journal entry to `.Jules/palette.md` for this learning? Actually, this is already a learning from memory?
Wait, I shouldn't add a journal entry if it's already in my memory, unless it's a new learning, but the prompt says:
"Your journal is NOT a log - only add entries for CRITICAL UX/accessibility learnings.
⚠️ ONLY add journal entries when you discover:
- An accessibility issue pattern specific to this app's components
...
❌ DO NOT journal routine work like:
- "Added ARIA label to button"
- Generic accessibility guidelines
- UX improvements without learnings"

So I will just make the fix.

## Plan Steps
1. **Modify `new_chat_screen.dart`**: Use `replace_with_git_merge_diff` to update `_startThread` to add a `SnackBarAction` for retrying.
2. **Visually confirm changes**: Use `cat -n zubia/lib/screens/new_chat_screen.dart` to verify the edit.
3. **Verify tests and format**: Run `cd zubia && flutter pub get && dart format . && dart analyze && flutter test` to ensure everything passes.
4. **Pre-commit instructions**: Complete pre-commit steps to ensure proper testing, verification, review, and reflection are done.
5. **Submit PR**: Use the `submit` tool to create a PR titled '🎨 Palette: Add retry action to chat creation error' with the appropriate description format.
