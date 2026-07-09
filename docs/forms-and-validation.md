# Forms & Validation in React Native

**Navigation:** [← Components & Styling](components-and-styling.md) | [Navigation →](navigation.md)

---

## Table of Contents

- [Overview](#overview)
- [Theory](#theory)
  - [Controlled vs Uncontrolled Inputs](#controlled-vs-uncontrolled-inputs)
  - [React Hook Form](#react-hook-form)
  - [Formik and Yup (Alternative)](#formik-and-yup-alternative)
  - [Validation Patterns](#validation-patterns)
  - [Keyboard Handling](#keyboard-handling)
  - [Error Display UX](#error-display-ux)
  - [Multi-Step Forms](#multi-step-forms)
  - [Accessibility in Forms](#accessibility-in-forms)
- [Code Examples](#code-examples)
- [Interview Questions & Answers](#interview-questions--answers)
- [Best Practices Summary](#best-practices-summary)

---

## Overview

Forms are where mobile apps collect user intent — login credentials, shipping addresses, payment details, profile settings. In React Native, form handling differs from the web in three critical ways: **keyboard management**, **touch-based interaction**, and **no native HTML form submission**.

Think of a React Native form as a **conversation at a counter** — the user fills fields one at a time, the keyboard slides up and covers half the screen, and you need to guide their attention to errors without the page-reflow patterns web developers rely on.

This guide covers controlled vs uncontrolled inputs, popular form libraries (React Hook Form, Formik), validation strategies, keyboard avoidance, error UX, multi-step flows, and accessibility — everything you'll encounter in React Native 0.73+ interviews.

---

## Theory

### Controlled vs Uncontrolled Inputs

| Pattern | State Owner | RN Props | When to Use |
|---------|------------|----------|-------------|
| **Controlled** | React state | `value` + `onChangeText` | Validation on change, masked input, dependent fields |
| **Uncontrolled** | Native component | `defaultValue` + ref | Simple forms, library-managed (RHF `Controller`) |

**Analogy:** A controlled input is a **puppet** — React pulls every string. An uncontrolled input is a **pet** — it lives its own life until you read it via a ref.

In React Native, `TextInput` has no `onChange` event with a synthetic event wrapper — you use `onChangeText` which passes the string directly:

```typescript
// Controlled
const [email, setEmail] = useState('');
<TextInput value={email} onChangeText={setEmail} />

// Uncontrolled
const inputRef = useRef<TextInput>(null);
<TextInput ref={inputRef} defaultValue="initial@email.com" />
```

**Performance note:** Controlled inputs re-render the component on every keystroke. For large forms, React Hook Form's uncontrolled approach with refs avoids this.

### React Hook Form

**React Hook Form (RHF)** is the dominant form library in modern React Native apps. It uses uncontrolled inputs by default, registering fields via refs and validating on demand.

**Why RHF for React Native:**

- Minimal re-renders — only the submitting/error state triggers renders
- Built-in validation (sync and async)
- `Controller` component bridges controlled third-party inputs
- Small bundle size (~9 KB gzipped)
- Excellent TypeScript support with schema resolvers (Zod, Yup)

**Core API:**

```typescript
const { control, handleSubmit, formState: { errors } } = useForm<FormData>({
  defaultValues: { email: '', password: '' },
  resolver: zodResolver(schema),
});
```

### Formik and Yup (Alternative)

**Formik** was the previous standard for React forms. It uses a centralized form state object and re-renders on every field change by default.

**Yup** is a schema validation library often paired with Formik or RHF via resolvers.

| Aspect | React Hook Form | Formik |
|--------|----------------|--------|
| Re-renders | Minimal (uncontrolled) | Every keystroke by default |
| Bundle size | Smaller | Larger |
| Learning curve | Moderate | Gentler for beginners |
| RN community trend | Preferred (2023+) | Legacy but still valid |
| Validation | Zod/Yup/custom via resolver | `validationSchema` prop natively |

Interview tip: Know both, recommend RHF for new projects, acknowledge Formik in existing codebases.

### Validation Patterns

**Three validation layers:**

1. **Inline / regex** — Quick format checks (email pattern, phone digits)
2. **Schema validation** — Declarative rules with Zod or Yup (preferred for complex forms)
3. **Async validation** — Server-side checks (username availability, coupon validity)

**Validation timing:**

| Mode | Trigger | UX |
|------|---------|-----|
| `onChange` | Every keystroke | Immediate feedback, can feel aggressive |
| `onBlur` | Field loses focus | Less intrusive, good default |
| `onSubmit` | Form submission | Minimal noise, errors appear late |
| `onTouched` | After first blur, then onChange | Best balance for most apps |

**Analogy:** Schema validation is a **checklist at the door** — every rule must pass before entry. Regex inline validation is a **bouncer glancing at IDs** — quick but limited.

### Keyboard Handling

The mobile keyboard covers ~40–50% of the screen. Without handling, the active input may be hidden behind it.

**Key tools:**

| Tool | Purpose |
|------|---------|
| `KeyboardAvoidingView` | Shifts content when keyboard appears |
| `keyboardVerticalOffset` | Adjusts for header/nav bar height |
| `keyboardShouldPersistTaps` | Allows tapping buttons while keyboard is open |
| `Keyboard.dismiss()` | Programmatically close keyboard |
| `react-native-keyboard-controller` | Modern alternative with smoother animations |
| `ScrollView` / `KeyboardAwareScrollView` | Scroll active input into view |

**Platform differences:**
- iOS: `behavior="padding"` works reliably
- Android: `behavior="height"` or `undefined`; often need `android:windowSoftInputMode="adjustResize"` in AndroidManifest

### Error Display UX

Mobile form errors require different UX than web:

1. **Inline field errors** — Red text below the input, red border on the field
2. **Error summary** — Scroll to first error on submit
3. **Toast/snackbar** — For server-level errors ("Network failed")
4. **Haptic feedback** — Subtle vibration on validation failure (iOS/Android)
5. **Focus management** — Auto-focus first invalid field after submit

**Principles:**
- Show errors **after** the user has interacted (touched), not on first render
- Use `accessibilityLiveRegion="polite"` for screen reader error announcements
- Don't clear the user's input on validation failure
- Distinguish client validation errors from server errors visually

### Multi-Step Forms

Multi-step (wizard) forms break complex flows into manageable screens — checkout, onboarding, KYC verification.

**Architecture patterns:**

1. **Single form, hidden steps** — One `useForm` instance, show/hide step components, validate per step
2. **State machine** — XState or custom step reducer for complex branching
3. **Navigation-based** — Each step is a screen in a stack navigator with shared context

**Key considerations:**
- Persist partial data (AsyncStorage/MMKV) for app-kill recovery
- Validate current step before advancing
- Show progress indicator (step 2 of 4)
- Allow back navigation without losing data
- Submit only on final step

### Accessibility in Forms

Mobile accessibility (VoiceOver/TalkBack) requires explicit attention:

- **`accessibilityLabel`** — Describes the field purpose ("Email address")
- **`accessibilityHint`** — Additional context ("Required for login")
- **`accessibilityRole`** — Use implicit TextInput role; set `"button"` on submit
- **`accessibilityState={{ disabled }}`** — Communicate disabled fields
- **Error association** — Link error text to input via `accessibilityLabelledBy` (Android) or include error in label
- **Focus order** — Logical tab order via `returnKeyType="next"` and `onSubmitEditing` to focus next field
- **Large touch targets** — Minimum 44×44 pt for interactive elements
- **Color contrast** — Error red must meet WCAG 4.5:1 against background
- **Don't rely on color alone** — Pair red border with error text and icon

---

## Code Examples

### Controlled vs Uncontrolled TextInput

```typescript
import React, { useRef, useState } from 'react';
import { Button, StyleSheet, Text, TextInput, View } from 'react-native';

export function ControlledVsUncontrolledDemo() {
  const [controlledValue, setControlledValue] = useState('');
  const uncontrolledRef = useRef<TextInput>(null);

  const readUncontrolled = () => {
    // In practice, use react-hook-form or onChangeText to capture value
    console.log('Uncontrolled ref:', uncontrolledRef.current);
  };

  return (
    <View style={styles.container}>
      <Text style={styles.label}>Controlled</Text>
      <TextInput
        style={styles.input}
        value={controlledValue}
        onChangeText={setControlledValue}
        placeholder="React owns this value"
        accessibilityLabel="Controlled text input"
      />
      <Text style={styles.preview}>Value: {controlledValue}</Text>

      <Text style={[styles.label, styles.spaced]}>Uncontrolled</Text>
      <TextInput
        ref={uncontrolledRef}
        style={styles.input}
        defaultValue=""
        placeholder="Native owns this value"
        accessibilityLabel="Uncontrolled text input"
      />
      <Button title="Read Uncontrolled Ref" onPress={readUncontrolled} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16 },
  label: { fontSize: 14, fontWeight: '600', marginBottom: 8 },
  spaced: { marginTop: 24 },
  input: {
    borderWidth: 1,
    borderColor: '#D1D5DB',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
  },
  preview: { marginTop: 8, color: '#6B7280', fontSize: 14 },
});
```

### React Hook Form with Zod Validation

```typescript
import React from 'react';
import {
  ActivityIndicator,
  Pressable,
  StyleSheet,
  Text,
  TextInput,
  View,
} from 'react-native';
import { Controller, useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const loginSchema = z.object({
  email: z
    .string()
    .min(1, 'Email is required')
    .email('Enter a valid email address'),
  password: z
    .string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Include at least one uppercase letter')
    .regex(/[0-9]/, 'Include at least one number'),
});

type LoginFormData = z.infer<typeof loginSchema>;

interface LoginFormProps {
  onSubmit: (data: LoginFormData) => Promise<void>;
}

export function LoginForm({ onSubmit }: LoginFormProps) {
  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting, isValid },
  } = useForm<LoginFormData>({
    resolver: zodResolver(loginSchema),
    mode: 'onBlur',
    defaultValues: { email: '', password: '' },
  });

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Sign In</Text>

      <Controller
        control={control}
        name="email"
        render={({ field: { onChange, onBlur, value } }) => (
          <View style={styles.field}>
            <Text style={styles.label}>Email</Text>
            <TextInput
              style={[styles.input, errors.email && styles.inputError]}
              value={value}
              onChangeText={onChange}
              onBlur={onBlur}
              keyboardType="email-address"
              autoCapitalize="none"
              autoComplete="email"
              textContentType="emailAddress"
              returnKeyType="next"
              accessibilityLabel="Email address"
              accessibilityHint="Required for sign in"
            />
            {errors.email && (
              <Text style={styles.error} accessibilityLiveRegion="polite">
                {errors.email.message}
              </Text>
            )}
          </View>
        )}
      />

      <Controller
        control={control}
        name="password"
        render={({ field: { onChange, onBlur, value } }) => (
          <View style={styles.field}>
            <Text style={styles.label}>Password</Text>
            <TextInput
              style={[styles.input, errors.password && styles.inputError]}
              value={value}
              onChangeText={onChange}
              onBlur={onBlur}
              secureTextEntry
              autoComplete="password"
              textContentType="password"
              returnKeyType="done"
              accessibilityLabel="Password"
            />
            {errors.password && (
              <Text style={styles.error} accessibilityLiveRegion="polite">
                {errors.password.message}
              </Text>
            )}
          </View>
        )}
      />

      <Pressable
        style={[styles.button, (!isValid || isSubmitting) && styles.buttonDisabled]}
        onPress={handleSubmit(onSubmit)}
        disabled={isSubmitting}
        accessibilityRole="button"
        accessibilityState={{ disabled: isSubmitting }}
      >
        {isSubmitting ? (
          <ActivityIndicator color="#FFFFFF" />
        ) : (
          <Text style={styles.buttonText}>Sign In</Text>
        )}
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 24, gap: 16 },
  title: { fontSize: 24, fontWeight: '700', marginBottom: 8 },
  field: { gap: 6 },
  label: { fontSize: 14, fontWeight: '600', color: '#374151' },
  input: {
    borderWidth: 1,
    borderColor: '#D1D5DB',
    borderRadius: 8,
    padding: 14,
    fontSize: 16,
    backgroundColor: '#FFFFFF',
  },
  inputError: { borderColor: '#DC2626' },
  error: { fontSize: 13, color: '#DC2626' },
  button: {
    backgroundColor: '#2563EB',
    paddingVertical: 16,
    borderRadius: 10,
    alignItems: 'center',
    marginTop: 8,
  },
  buttonDisabled: { opacity: 0.6 },
  buttonText: { color: '#FFFFFF', fontSize: 16, fontWeight: '600' },
});
```

### Formik with Yup (Alternative Approach)

```typescript
import React from 'react';
import { Pressable, StyleSheet, Text, TextInput, View } from 'react-native';
import { Formik } from 'formik';
import * as Yup from 'yup';

const profileSchema = Yup.object().shape({
  displayName: Yup.string()
    .min(2, 'Name must be at least 2 characters')
    .max(50, 'Name must be under 50 characters')
    .required('Display name is required'),
  bio: Yup.string().max(160, 'Bio must be under 160 characters'),
  website: Yup.string().url('Enter a valid URL').nullable(),
});

interface ProfileValues {
  displayName: string;
  bio: string;
  website: string;
}

export function ProfileFormFormik() {
  const initialValues: ProfileValues = {
    displayName: '',
    bio: '',
    website: '',
  };

  return (
    <Formik
      initialValues={initialValues}
      validationSchema={profileSchema}
      validateOnBlur
      validateOnChange={false}
      onSubmit={(values) => console.log('Submitted:', values)}
    >
      {({
        handleChange,
        handleBlur,
        handleSubmit,
        values,
        errors,
        touched,
        isSubmitting,
      }) => (
        <View style={styles.container}>
          <Text style={styles.label}>Display Name</Text>
          <TextInput
            style={[
              styles.input,
              touched.displayName && errors.displayName && styles.inputError,
            ]}
            value={values.displayName}
            onChangeText={handleChange('displayName')}
            onBlur={handleBlur('displayName')}
            accessibilityLabel="Display name"
          />
          {touched.displayName && errors.displayName && (
            <Text style={styles.error}>{errors.displayName}</Text>
          )}

          <Text style={[styles.label, styles.spaced]}>Bio</Text>
          <TextInput
            style={[
              styles.input,
              styles.multiline,
              touched.bio && errors.bio && styles.inputError,
            ]}
            value={values.bio}
            onChangeText={handleChange('bio')}
            onBlur={handleBlur('bio')}
            multiline
            maxLength={160}
            accessibilityLabel="Bio"
          />
          {touched.bio && errors.bio && (
            <Text style={styles.error}>{errors.bio}</Text>
          )}

          <Pressable
            style={styles.button}
            onPress={() => handleSubmit()}
            disabled={isSubmitting}
          >
            <Text style={styles.buttonText}>Save Profile</Text>
          </Pressable>
        </View>
      )}
    </Formik>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16 },
  label: { fontSize: 14, fontWeight: '600', marginBottom: 6 },
  spaced: { marginTop: 16 },
  input: {
    borderWidth: 1,
    borderColor: '#D1D5DB',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
  },
  multiline: { minHeight: 80, textAlignVertical: 'top' },
  inputError: { borderColor: '#DC2626' },
  error: { color: '#DC2626', fontSize: 13, marginTop: 4 },
  button: {
    backgroundColor: '#2563EB',
    padding: 16,
    borderRadius: 10,
    alignItems: 'center',
    marginTop: 24,
  },
  buttonText: { color: '#FFFFFF', fontWeight: '600', fontSize: 16 },
});
```

### KeyboardAvoidingView with ScrollView

```typescript
import React, { useRef } from 'react';
import {
  KeyboardAvoidingView,
  Platform,
  Pressable,
  ScrollView,
  StyleSheet,
  Text,
  TextInput,
  View,
} from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';

export function KeyboardAwareForm() {
  const insets = useSafeAreaInsets();
  const emailRef = useRef<TextInput>(null);
  const passwordRef = useRef<TextInput>(null);

  return (
    <KeyboardAvoidingView
      style={styles.flex}
      behavior={Platform.OS === 'ios' ? 'padding' : undefined}
      keyboardVerticalOffset={insets.top + 56} // header height + safe area
    >
      <ScrollView
        contentContainerStyle={styles.scrollContent}
        keyboardShouldPersistTaps="handled"
        showsVerticalScrollIndicator={false}
      >
        <View style={styles.form}>
          <Text style={styles.title}>Create Account</Text>

          <Text style={styles.label}>Full Name</Text>
          <TextInput
            style={styles.input}
            placeholder="Jane Doe"
            returnKeyType="next"
            onSubmitEditing={() => emailRef.current?.focus()}
            accessibilityLabel="Full name"
          />

          <Text style={styles.label}>Email</Text>
          <TextInput
            ref={emailRef}
            style={styles.input}
            keyboardType="email-address"
            autoCapitalize="none"
            returnKeyType="next"
            onSubmitEditing={() => passwordRef.current?.focus()}
            accessibilityLabel="Email address"
          />

          <Text style={styles.label}>Password</Text>
          <TextInput
            ref={passwordRef}
            style={styles.input}
            secureTextEntry
            returnKeyType="done"
            accessibilityLabel="Password"
          />

          <Pressable style={styles.button} accessibilityRole="button">
            <Text style={styles.buttonText}>Register</Text>
          </Pressable>
        </View>
      </ScrollView>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  flex: { flex: 1 },
  scrollContent: { flexGrow: 1, justifyContent: 'center', padding: 24 },
  form: { gap: 8 },
  title: { fontSize: 24, fontWeight: '700', marginBottom: 16 },
  label: { fontSize: 14, fontWeight: '600', color: '#374151', marginTop: 8 },
  input: {
    borderWidth: 1,
    borderColor: '#D1D5DB',
    borderRadius: 8,
    padding: 14,
    fontSize: 16,
  },
  button: {
    backgroundColor: '#2563EB',
    padding: 16,
    borderRadius: 10,
    alignItems: 'center',
    marginTop: 24,
  },
  buttonText: { color: '#FFFFFF', fontWeight: '600', fontSize: 16 },
});
```

### Multi-Step Form with Step Validation

```typescript
import React, { useState } from 'react';
import { Pressable, StyleSheet, Text, TextInput, View } from 'react-native';
import { useForm, Controller } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const step1Schema = z.object({
  firstName: z.string().min(1, 'First name is required'),
  lastName: z.string().min(1, 'Last name is required'),
});

const step2Schema = z.object({
  address: z.string().min(5, 'Address is required'),
  city: z.string().min(1, 'City is required'),
  zipCode: z.string().regex(/^\d{5}(-\d{4})?$/, 'Invalid ZIP code'),
});

type Step1Data = z.infer<typeof step1Schema>;
type Step2Data = z.infer<typeof step2Schema>;
type CheckoutData = Step1Data & Step2Data;

const TOTAL_STEPS = 2;

export function MultiStepCheckoutForm() {
  const [step, setStep] = useState(0);

  const {
    control,
    handleSubmit,
    trigger,
    getValues,
    formState: { errors },
  } = useForm<CheckoutData>({
    resolver: zodResolver(step === 0 ? step1Schema : step2Schema),
    defaultValues: {
      firstName: '',
      lastName: '',
      address: '',
      city: '',
      zipCode: '',
    },
    mode: 'onBlur',
  });

  const goNext = async () => {
    const valid = await trigger(['firstName', 'lastName']);
    if (valid) setStep(1);
  };

  const goBack = () => setStep(0);

  const onSubmit = (data: CheckoutData) => {
    console.log('Checkout complete:', data);
  };

  return (
    <View style={styles.container}>
      <Text style={styles.progress}>
        Step {step + 1} of {TOTAL_STEPS}
      </Text>
      <View style={styles.progressBar}>
        <View
          style={[styles.progressFill, { width: `${((step + 1) / TOTAL_STEPS) * 100}%` }]}
        />
      </View>

      {step === 0 && (
        <View style={styles.step}>
          <Text style={styles.stepTitle}>Personal Info</Text>
          <Controller
            control={control}
            name="firstName"
            render={({ field: { onChange, onBlur, value } }) => (
              <View style={styles.field}>
                <TextInput
                  style={[styles.input, errors.firstName && styles.inputError]}
                  placeholder="First Name"
                  value={value}
                  onChangeText={onChange}
                  onBlur={onBlur}
                  accessibilityLabel="First name"
                />
                {errors.firstName && (
                  <Text style={styles.error}>{errors.firstName.message}</Text>
                )}
              </View>
            )}
          />
          <Controller
            control={control}
            name="lastName"
            render={({ field: { onChange, onBlur, value } }) => (
              <View style={styles.field}>
                <TextInput
                  style={[styles.input, errors.lastName && styles.inputError]}
                  placeholder="Last Name"
                  value={value}
                  onChangeText={onChange}
                  onBlur={onBlur}
                  accessibilityLabel="Last name"
                />
                {errors.lastName && (
                  <Text style={styles.error}>{errors.lastName.message}</Text>
                )}
              </View>
            )}
          />
          <Pressable style={styles.button} onPress={goNext}>
            <Text style={styles.buttonText}>Continue</Text>
          </Pressable>
        </View>
      )}

      {step === 1 && (
        <View style={styles.step}>
          <Text style={styles.stepTitle}>Shipping Address</Text>
          <Controller
            control={control}
            name="address"
            render={({ field: { onChange, onBlur, value } }) => (
              <View style={styles.field}>
                <TextInput
                  style={[styles.input, errors.address && styles.inputError]}
                  placeholder="Street Address"
                  value={value}
                  onChangeText={onChange}
                  onBlur={onBlur}
                  accessibilityLabel="Street address"
                />
                {errors.address && (
                  <Text style={styles.error}>{errors.address.message}</Text>
                )}
              </View>
            )}
          />
          <Controller
            control={control}
            name="city"
            render={({ field: { onChange, onBlur, value } }) => (
              <View style={styles.field}>
                <TextInput
                  style={[styles.input, errors.city && styles.inputError]}
                  placeholder="City"
                  value={value}
                  onChangeText={onChange}
                  onBlur={onBlur}
                  accessibilityLabel="City"
                />
                {errors.city && (
                  <Text style={styles.error}>{errors.city.message}</Text>
                )}
              </View>
            )}
          />
          <Controller
            control={control}
            name="zipCode"
            render={({ field: { onChange, onBlur, value } }) => (
              <View style={styles.field}>
                <TextInput
                  style={[styles.input, errors.zipCode && styles.inputError]}
                  placeholder="ZIP Code"
                  value={value}
                  onChangeText={onChange}
                  onBlur={onBlur}
                  keyboardType="number-pad"
                  accessibilityLabel="ZIP code"
                />
                {errors.zipCode && (
                  <Text style={styles.error}>{errors.zipCode.message}</Text>
                )}
              </View>
            )}
          />
          <View style={styles.buttonRow}>
            <Pressable style={styles.secondaryButton} onPress={goBack}>
              <Text style={styles.secondaryText}>Back</Text>
            </Pressable>
            <Pressable style={styles.button} onPress={handleSubmit(onSubmit)}>
              <Text style={styles.buttonText}>Place Order</Text>
            </Pressable>
          </View>
        </View>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 24 },
  progress: { fontSize: 14, color: '#6B7280', marginBottom: 8 },
  progressBar: {
    height: 4,
    backgroundColor: '#E5E7EB',
    borderRadius: 2,
    marginBottom: 24,
  },
  progressFill: { height: 4, backgroundColor: '#2563EB', borderRadius: 2 },
  step: { gap: 12 },
  stepTitle: { fontSize: 20, fontWeight: '700', marginBottom: 8 },
  field: { gap: 4 },
  input: {
    borderWidth: 1,
    borderColor: '#D1D5DB',
    borderRadius: 8,
    padding: 14,
    fontSize: 16,
  },
  inputError: { borderColor: '#DC2626' },
  error: { fontSize: 13, color: '#DC2626' },
  button: {
    flex: 1,
    backgroundColor: '#2563EB',
    padding: 16,
    borderRadius: 10,
    alignItems: 'center',
  },
  buttonText: { color: '#FFFFFF', fontWeight: '600' },
  buttonRow: { flexDirection: 'row', gap: 12, marginTop: 8 },
  secondaryButton: {
    padding: 16,
    borderRadius: 10,
    borderWidth: 1,
    borderColor: '#D1D5DB',
    alignItems: 'center',
  },
  secondaryText: { color: '#374151', fontWeight: '600' },
});
```

### Accessible Form Field Component

```typescript
import React from 'react';
import { StyleSheet, Text, TextInput, TextInputProps, View } from 'react-native';

interface AccessibleFieldProps extends TextInputProps {
  label: string;
  error?: string;
  hint?: string;
  required?: boolean;
}

export function AccessibleField({
  label,
  error,
  hint,
  required = false,
  ...inputProps
}: AccessibleFieldProps) {
  const errorId = `${label}-error`;
  const hintId = `${label}-hint`;

  return (
    <View style={styles.container}>
      <Text style={styles.label} nativeID={`${label}-label`}>
        {label}
        {required && <Text style={styles.required}> *</Text>}
      </Text>

      {hint && (
        <Text style={styles.hint} nativeID={hintId}>
          {hint}
        </Text>
      )}

      <TextInput
        {...inputProps}
        style={[styles.input, error && styles.inputError, inputProps.style]}
        accessibilityLabel={label}
        accessibilityHint={hint}
        accessibilityLabelledBy={`${label}-label`}
        accessibilityState={{
          disabled: inputProps.editable === false,
        }}
        aria-invalid={!!error}
      />

      {error && (
        <Text
          style={styles.error}
          nativeID={errorId}
          accessibilityLiveRegion="polite"
          accessibilityRole="alert"
        >
          {error}
        </Text>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { gap: 6, marginBottom: 16 },
  label: { fontSize: 14, fontWeight: '600', color: '#374151' },
  required: { color: '#DC2626' },
  hint: { fontSize: 13, color: '#6B7280' },
  input: {
    borderWidth: 1,
    borderColor: '#D1D5DB',
    borderRadius: 8,
    padding: 14,
    fontSize: 16,
    minHeight: 48,
  },
  inputError: { borderColor: '#DC2626', borderWidth: 2 },
  error: { fontSize: 13, color: '#DC2626', fontWeight: '500' },
});
```

---

## Interview Questions & Answers

### Q1: What is the difference between controlled and uncontrolled inputs in React Native?

**Answer:**

**Controlled inputs** bind the `TextInput` value to React state:

```typescript
const [text, setText] = useState('');
<TextInput value={text} onChangeText={setText} />
```

React is the single source of truth. Every keystroke calls `onChangeText`, updates state, and triggers a re-render. This enables real-time validation, input masking, character counters, and dependent field logic.

**Uncontrolled inputs** let the native component manage its own value:

```typescript
const ref = useRef<TextInput>(null);
<TextInput ref={ref} defaultValue="initial" />
```

The value lives on the native side until you read it (via ref or a form library's internal registration). React Hook Form uses this approach by default — fields register via refs, avoiding per-keystroke re-renders.

**Key differences in React Native vs web:**

| Aspect | Web | React Native |
|--------|-----|-------------|
| Change handler | `onChange` (event object) | `onChangeText` (string directly) |
| Uncontrolled default | `defaultValue` | `defaultValue` |
| Value prop | `value` | `value` |

**When to use controlled:** Input masking (`(555) 123-4567`), live search filtering, character limits with visual feedback, conditional field visibility based on current value.

**When to use uncontrolled:** Large forms where re-render performance matters, simple data collection with validation on submit/blur, React Hook Form managed fields.

**Interview tip:** Mention that `Controller` from RHF gives you controlled behavior when needed (third-party pickers, masked inputs) while keeping the rest of the form uncontrolled.

---

### Q2: How do you integrate React Hook Form with React Native? Walk through a complete setup.

**Answer:**

**Installation:**

```bash
npm install react-hook-form @hookform/resolvers zod
```

**Setup steps:**

1. **Define a Zod schema** for type-safe validation
2. **Initialize `useForm`** with `resolver: zodResolver(schema)` and `defaultValues`
3. **Wrap each `TextInput` in `Controller`** to bridge RHF with RN components
4. **Display errors** from `formState.errors`
5. **Submit via `handleSubmit(onSubmit)`**

**Complete pattern:**

```typescript
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

type FormData = z.infer<typeof schema>;

const { control, handleSubmit, formState: { errors, isSubmitting } } = useForm<FormData>({
  resolver: zodResolver(schema),
  mode: 'onBlur',
  defaultValues: { email: '', password: '' },
});

<Controller
  control={control}
  name="email"
  render={({ field: { onChange, onBlur, value } }) => (
    <TextInput
      value={value}
      onChangeText={onChange}
      onBlur={onBlur}
      keyboardType="email-address"
      autoCapitalize="none"
    />
  )}
/>
```

**Why RHF excels on mobile:**

- **Performance** — No re-render per keystroke across the entire form tree
- **Validation modes** — `onBlur` avoids aggressive error display while typing
- **Async validation** — `resolver` supports async schema checks (username availability)
- **TypeScript** — `z.infer<typeof schema>` gives form data types for free
- **Small bundle** — Critical for mobile app size budgets

**RN-specific props to always set:**
- `autoComplete` / `textContentType` — Enables password autofill (iOS Keychain, Android Autofill)
- `returnKeyType="next"` + focus chaining — Smooth field-to-field navigation
- `keyboardType` — Appropriate keyboard for email, phone, numeric fields

---

### Q3: When would you choose Formik + Yup over React Hook Form? Compare both approaches.

**Answer:**

**Formik + Yup strengths:**

- **Centralized form state** — Single `values` object easy to inspect and debug
- **Gentler learning curve** — Render props pattern is explicit and readable
- **Yup integration is first-class** — `validationSchema` prop, no resolver needed
- **Mature ecosystem** — Extensive tutorials, many existing codebases use it
- **Field-level components** — `<Field>` component reduces boilerplate

**React Hook Form strengths:**

- **Performance** — Uncontrolled by default, minimal re-renders
- **Smaller bundle** — ~9 KB vs Formik's ~15 KB + Yup
- **Modern community preference** — Default choice for new RN projects since ~2022
- **Better TypeScript inference** — Especially with Zod resolver
- **Less boilerplate** — No render props wrapping entire form

**Comparison table:**

| Criteria | React Hook Form + Zod | Formik + Yup |
|----------|----------------------|--------------|
| Re-renders per keystroke | Only affected fields | Entire form by default |
| Validation library | Zod (preferred) or Yup via resolver | Yup natively |
| RN community trend | Primary choice | Legacy/alternative |
| Multi-step forms | `trigger()` per step | `validateForm()` per step |
| Third-party inputs | `Controller` wrapper | `<Field component={...}>` |

**When to recommend Formik:**
- Maintaining an existing Formik codebase
- Team already proficient with Formik/Yup
- Small forms where performance difference is negligible

**When to recommend RHF:**
- New projects
- Large forms (10+ fields)
- Performance-sensitive screens
- Teams preferring Zod over Yup

Interview tip: Don't dismiss Formik — show you know both and can articulate trade-offs rather than blindly recommending the trendy choice.

---

### Q4: What validation patterns do you use in React Native forms — regex, schema validation, and async checks?

**Answer:**

**1. Inline regex validation:**

Best for simple format checks applied directly in schema or custom validators:

```typescript
const phoneRegex = /^\+?[1-9]\d{1,14}$/;

// In Zod
phone: z.string().regex(phoneRegex, 'Invalid phone number'),

// Custom RHF rule
validate: (value) => phoneRegex.test(value) || 'Invalid phone number',
```

**2. Schema validation (preferred for complex forms):**

Declarative, composable, type-safe:

```typescript
const schema = z.object({
  email: z.string().email('Invalid email'),
  age: z.number().min(18, 'Must be 18 or older'),
  password: z.string()
    .min(8)
    .regex(/[A-Z]/, 'Need uppercase')
    .regex(/[0-9]/, 'Need number'),
  confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
  message: 'Passwords must match',
  path: ['confirmPassword'],
});
```

**3. Async validation:**

For server-side checks — username availability, email uniqueness, coupon validity:

```typescript
const schema = z.object({
  username: z.string().refine(
    async (name) => {
      const res = await fetch(`/api/check-username?name=${name}`);
      const { available } = await res.json();
      return available;
    },
    { message: 'Username is taken' },
  ),
});
```

With RHF, set `mode: 'onBlur'` for async checks to avoid firing on every keystroke.

**Validation timing strategy:**

| Form Type | Recommended Mode |
|-----------|-----------------|
| Login | `onSubmit` — don't nag before user finishes |
| Registration | `onBlur` — validate after field completion |
| Search/filter | `onChange` — immediate feedback needed |
| Payment | `onBlur` + `onSubmit` — strict, validate everything before charge |

**Error message best practices:**
- Be specific: "Password must include a number" not "Invalid input"
- Place error near the field, not in a distant toast
- Use `accessibilityLiveRegion="polite"` for screen reader announcement

---

### Q5: How do you handle the keyboard in React Native forms?

**Answer:**

The mobile keyboard is the biggest UX difference from web forms. Key tools and patterns:

**1. KeyboardAvoidingView:**

```typescript
<KeyboardAvoidingView
  behavior={Platform.OS === 'ios' ? 'padding' : undefined}
  keyboardVerticalOffset={headerHeight + insets.top}
  style={{ flex: 1 }}
>
  {/* form content */}
</KeyboardAvoidingView>
```

- iOS: `behavior="padding"` adds bottom padding equal to keyboard height
- Android: Often rely on `android:windowSoftInputMode="adjustResize"` in AndroidManifest instead
- `keyboardVerticalOffset` accounts for navigation headers and safe area

**2. keyboardShouldPersistTaps on ScrollView:**

```typescript
<ScrollView keyboardShouldPersistTaps="handled">
```

| Value | Behavior |
|-------|----------|
| `'never'` (default) | Taps outside inputs dismiss keyboard first; buttons require double-tap |
| `'always'` | All taps go through immediately; keyboard stays open |
| `'handled'` | Taps on touchables (buttons) work; taps on empty space dismiss keyboard |

**Use `'handled'`** for forms with submit buttons — users shouldn't need to dismiss the keyboard before tapping Submit.

**3. Focus chaining:**

```typescript
<TextInput
  returnKeyType="next"
  onSubmitEditing={() => nextFieldRef.current?.focus()}
  blurOnSubmit={false}
/>
```

Last field uses `returnKeyType="done"` and calls `Keyboard.dismiss()`.

**4. Keyboard.dismiss() on submit/background tap:**

```typescript
import { Keyboard, TouchableWithoutFeedback } from 'react-native';

<TouchableWithoutFeedback onPress={Keyboard.dismiss}>
  <View>{/* form */}</View>
</TouchableWithoutFeedback>
```

**5. Modern alternative — react-native-keyboard-controller:**

Provides smoother keyboard animations, `KeyboardAwareScrollView`, and consistent cross-platform behavior. Increasingly preferred over `KeyboardAvoidingView` in production apps.

**Common pitfalls:**
- Forgetting `keyboardVerticalOffset` — content still hidden behind keyboard
- Nesting `KeyboardAvoidingView` inside another — double offset
- Not using `keyboardShouldPersistTaps="handled"` — submit button appears unresponsive
- Android `adjustPan` vs `adjustResize` — `adjustResize` is usually correct for forms

---

### Q6: What are best practices for displaying form errors in React Native?

**Answer:**

Mobile error UX requires intentional design — there's no browser-native validation tooltip.

**1. Inline field errors (primary pattern):**

```typescript
<TextInput
  style={[styles.input, error && styles.inputError]}
  accessibilityLabel="Email address"
/>
{error && (
  <Text style={styles.errorText} accessibilityLiveRegion="polite">
    {error}
  </Text>
)}
```

Visual signals: red border (`borderColor: '#DC2626'`), error text below field, optional error icon.

**2. Show errors at the right time:**

- **Not on mount** — Empty form shouldn't show "Email is required"
- **After blur (`onBlur`)** — User finished with the field
- **On submit** — Show all remaining errors, scroll to first invalid field
- RHF: use `mode: 'onBlur'` or `mode: 'onTouched'`

**3. Scroll to first error on submit:**

```typescript
const onInvalid = (errors: FieldErrors) => {
  const firstErrorField = Object.keys(errors)[0];
  // Scroll to or focus the first error field
};
```

**4. Distinguish error types:**

| Error Type | Display |
|------------|---------|
| Field validation | Inline red text below field |
| Server/form-level | Banner at top or toast/snackbar |
| Network failure | Modal or toast with retry action |

**5. Don't destroy user input** — Never clear fields on validation failure. Preserve what the user typed.

**6. Haptic feedback (optional):**

```typescript
import * as Haptics from 'expo-haptics';
// On validation failure
Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error);
```

**7. Accessibility:**
- `accessibilityLiveRegion="polite"` on error text — VoiceOver/TalkBack announces errors
- Don't rely on color alone — include text message and border change
- `accessibilityRole="alert"` for critical errors

**Anti-patterns to mention in interviews:**
- Alert.alert for every field error — disruptive
- Single error toast with no field association — user can't find the problem
- Validating on every keystroke for password rules — show rules upfront, validate on blur

---

### Q7: How do you implement multi-step forms in React Native?

**Answer:**

Multi-step forms divide complex data collection into sequential screens — checkout, onboarding, KYC.

**Architecture options:**

**1. Single form instance, conditional steps (recommended for 2–5 steps):**

```typescript
const [step, setStep] = useState(0);
const form = useForm<FullFormData>({ /* all fields */ });

const nextStep = async () => {
  const fieldsForStep = step === 0
    ? ['firstName', 'lastName'] as const
    : ['address', 'city'] as const;
  const valid = await form.trigger(fieldsForStep);
  if (valid) setStep((s) => s + 1);
};
```

One form state persists data across steps. Validate only current step fields before advancing.

**2. Navigation-based steps:**

Each step is a screen in a stack navigator. Form state lives in React Context or Zustand store shared across screens. Better for 5+ steps or steps with very different UIs.

**3. State machine (XState):**

For complex branching (step 3a vs 3b based on answer). Overkill for simple wizards but excellent for KYC/compliance flows.

**Essential features:**

| Feature | Implementation |
|---------|---------------|
| Progress indicator | "Step 2 of 4" text + progress bar |
| Back navigation | Preserve entered data, don't re-validate on back |
| Partial persistence | Save to AsyncStorage/MMKV on each step advance |
| Step validation | `trigger(currentStepFields)` before advancing |
| Final submit | Only call API on last step |
| Keyboard handling | Each step screen needs KeyboardAvoidingView |

**Data persistence for app-kill recovery:**

```typescript
useEffect(() => {
  AsyncStorage.setItem('checkout-draft', JSON.stringify(getValues()));
}, [watch()]);

// On mount
useEffect(() => {
  AsyncStorage.getItem('checkout-draft').then((draft) => {
    if (draft) reset(JSON.parse(draft));
  });
}, []);
```

**Interview tip:** Mention that React Navigation's stack naturally supports back gesture on iOS — ensure back doesn't skip validation on the *forward* direction while allowing free backward navigation.

---

### Q8: How do you make forms accessible in React Native?

**Answer:**

Accessible forms ensure VoiceOver (iOS) and TalkBack (Android) users can complete every field independently.

**1. Label every input:**

```typescript
<TextInput
  accessibilityLabel="Email address"
  accessibilityHint="Required for account login"
/>
```

Don't rely on placeholder text as the only label — placeholders disappear on focus.

**2. Associate labels and errors:**

```typescript
<Text nativeID="email-label">Email</Text>
<TextInput accessibilityLabelledBy="email-label" />
{error && (
  <Text nativeID="email-error" accessibilityLiveRegion="polite" accessibilityRole="alert">
    {error}
  </Text>
)}
```

**3. Focus management:**

- `returnKeyType="next"` chains fields logically
- `onSubmitEditing={() => nextRef.current?.focus()}`
- After submit error, focus first invalid field programmatically
- `autoFocus` on first field of each step

**4. Touch target size:**

Minimum **44×44 pt** (iOS HIG) / **48×48 dp** (Material) for buttons, checkboxes, and radio buttons.

**5. Color and contrast:**

- Error states: red border + text message (not color alone)
- WCAG 4.5:1 contrast ratio for error text against background
- Required field indicator: asterisk + "(required)" in label, not just red asterisk

**6. Disabled and loading states:**

```typescript
<Pressable
  accessibilityRole="button"
  accessibilityState={{ disabled: isSubmitting, busy: isSubmitting }}
>
```

**7. Screen reader testing checklist:**

- [ ] Every field announces its label and current value
- [ ] Errors are announced when they appear (`accessibilityLiveRegion`)
- [ ] Submit button announces loading state
- [ ] Toggle/switch fields announce on/off state
- [ ] Form can be completed without sighted assistance

**8. Platform autofill support:**

```typescript
<TextInput
  autoComplete="email"
  textContentType="emailAddress"  // iOS
  importantForAutofill="yes"       // Android
/>
```

Enables password managers and autofill — critical accessibility feature for users with motor impairments.

**Interview tip:** Mention that accessibility isn't optional — App Store and Play Store reviews increasingly flag inaccessible apps, and ADA/compliance lawsuits apply to mobile apps in several jurisdictions.

---

## Best Practices Summary

| Practice | Reason |
|----------|--------|
| Use React Hook Form + Zod for new projects | Minimal re-renders, type-safe validation |
| Set `mode: 'onBlur'` for most forms | Avoids aggressive errors while typing |
| Always use `keyboardShouldPersistTaps="handled"` | Submit buttons work with keyboard open |
| Wrap forms in `KeyboardAvoidingView` | Prevents keyboard covering active input |
| Chain fields with `returnKeyType="next"` | Smooth keyboard navigation between fields |
| Set `autoComplete` and `textContentType` | Enables autofill and password managers |
| Show inline errors below fields | Mobile has no browser validation tooltips |
| Use `accessibilityLiveRegion="polite"` on errors | Screen readers announce validation failures |
| Validate per step in multi-step forms | Don't block step 2 for step 1 errors |
| Persist partial form data to storage | Recover from app kill during long forms |
| Distinguish client vs server errors visually | Users need different actions for each |
| Never use placeholder as the only label | Placeholders disappear on focus — bad for a11y |

---

**Navigation:** [← Components & Styling](components-and-styling.md) | [Navigation →](navigation.md)
