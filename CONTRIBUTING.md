# Contributing to Premium Pet Store

First off, thank you for considering contributing to Premium Pet Store! 🎉

## 🤝 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include:

- **Clear title and description**
- **Steps to reproduce**
- **Expected vs actual behavior**
- **Screenshots** (if applicable)
- **Device/OS information**
- **Flutter/Dart version**

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear title**
- **Provide detailed description**
- **Explain why this would be useful**
- **Include mockups** (if applicable)

### Pull Requests

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Follow the code style guidelines
5. Test your changes thoroughly
6. Commit with clear messages (`git commit -m 'Add amazing feature'`)
7. Push to your branch (`git push origin feature/amazing-feature`)
8. Open a Pull Request

## 📝 Code Style Guidelines

### Dart/Flutter

- Use `flutter format` before committing
- Follow [Effective Dart](https://dart.dev/guides/language/effective-dart)
- Use meaningful variable names
- Add comments for complex logic
- Keep functions small and focused

### File Naming

- Use snake_case: `product_card.dart`
- Classes use PascalCase: `ProductCard`
- Variables use camelCase: `productName`

### Code Organization

```dart
// Good
class ProductCard extends StatelessWidget {
  final Product product;
  
  const ProductCard({
    super.key,
    required this.product,
  });
  
  @override
  Widget build(BuildContext context) {
    return Container(
      // Widget implementation
    );
  }
}

// Avoid
class productcard extends StatelessWidget {
  // Implementation
}
```

## 🧪 Testing

- Write tests for new features
- Ensure all tests pass: `flutter test`
- Test on multiple devices
- Test both Android and iOS (if applicable)

## 📦 Commit Messages

Use clear and descriptive commit messages:

```
✅ Good:
- feat: Add product filtering feature
- fix: Resolve cart calculation bug
- docs: Update installation guide
- style: Format code with flutter format
- refactor: Reorganize product models

❌ Avoid:
- update
- fix bug
- changes
```

## 🌿 Branch Naming

- Feature: `feature/feature-name`
- Bug fix: `fix/bug-description`
- Documentation: `docs/update-readme`
- Refactor: `refactor/component-name`

## 📋 Pull Request Template

```markdown
## Description
[Describe your changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Code refactoring

## Testing
- [ ] Tested on Android
- [ ] Tested on iOS
- [ ] Added unit tests
- [ ] All tests passing

## Screenshots (if applicable)
[Add screenshots]

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Commented complex code
- [ ] Documentation updated
- [ ] No new warnings
```

## 🎨 Design Guidelines

- Follow Material Design principles
- Maintain consistent spacing (8px, 16px, 24px, 32px)
- Use theme colors from `app_theme.dart`
- Keep rounded corners consistent (16-24px)
- Ensure dark mode compatibility

## 🔍 Code Review Process

1. Maintainers will review your PR
2. Address any requested changes
3. Once approved, PR will be merged
4. Your contribution will be credited

## 📞 Questions?

Feel free to ask questions by:
- Opening an issue
- Contacting maintainers
- Joining our community chat

## 🙏 Thank You!

Your contributions help make Premium Pet Store better for everyone!

---

Happy Coding! 🚀
