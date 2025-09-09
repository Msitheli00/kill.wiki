Main App Component (`/App.tsx`)
```tsx
import { useState } from 'react';
import { WelcomeScreen } from './components/WelcomeScreen';
import { RegisterScreen } from './components/RegisterScreen';
import { VerificationScreen } from './components/VerificationScreen';
import { ForgotPasswordScreen } from './components/ForgotPasswordScreen';

export default function App() {
  const [currentScreen, setCurrentScreen] = useState('welcome');

  const handleNavigate = (screen: string) => {
    setCurrentScreen(screen);
  };

  const renderScreen = () => {
    switch (currentScreen) {
      case 'welcome':
        return <WelcomeScreen onNavigate={handleNavigate} />;
      case 'register':
        return <RegisterScreen onNavigate={handleNavigate} />;
      case 'verification':
        return <VerificationScreen onNavigate={handleNavigate} />;
      case 'forgot-password':
        return <ForgotPasswordScreen onNavigate={handleNavigate} />;
      default:
        return <WelcomeScreen onNavigate={handleNavigate} />;
    }
  };

  return (
    <div className="w-full h-screen overflow-hidden">
      {renderScreen()}
    </div>
  );
}
```

Welcome/Login Screen (`/components/WelcomeScreen.tsx`)
```tsx
import { Button } from "./ui/button";
import { Input } from "./ui/input";
import { Chrome, Facebook, Instagram } from "lucide-react";

interface WelcomeScreenProps {
  onNavigate: (screen: string) => void;
}

export function WelcomeScreen({ onNavigate }: WelcomeScreenProps) {
  return (
    <div className="min-h-screen bg-black relative overflow-hidden flex flex-col">
      {/* Blue gradient background */}
      <div className="absolute inset-0 bg-gradient-to-br from-blue-600 via-blue-800 to-black opacity-90" />
      <div className="absolute top-0 right-0 w-72 h-72 bg-blue-500 rounded-full blur-3xl opacity-30 -translate-y-32 translate-x-32" />
      <div className="absolute bottom-0 left-0 w-64 h-64 bg-blue-400 rounded-full blur-3xl opacity-20 translate-y-32 -translate-x-32" />
      
      <div className="relative z-10 flex-1 flex flex-col justify-center px-8">
        <div className="w-full max-w-sm mx-auto">
          <h1 className="text-white text-center mb-2">Welcome</h1>
          <p className="text-white/70 text-center mb-12">Sign in to your account</p>
          
          <div className="space-y-4 mb-6">
            <Input 
              type="email" 
              placeholder="Email"
              className="bg-white/10 border-white/20 text-white placeholder:text-white/60 h-12"
            />
            <Input 
              type="password" 
              placeholder="Password"
              className="bg-white/10 border-white/20 text-white placeholder:text-white/60 h-12"
            />
          </div>
          
          <Button 
            className="w-full bg-blue-500 hover:bg-blue-600 text-white h-12 mb-6"
            onClick={() => onNavigate('register')}
          >
            Sign In
          </Button>
          
          <div className="flex items-center justify-center space-x-6 mb-8">
            <Chrome className="w-6 h-6 text-white/60 cursor-pointer hover:text-white transition-colors" />
            <Facebook className="w-6 h-6 text-white/60 cursor-pointer hover:text-white transition-colors" />
            <Instagram className="w-6 h-6 text-white/60 cursor-pointer hover:text-white transition-colors" />
          </div>
          
          <div className="text-center">
            <button 
              onClick={() => onNavigate('register')}
              className="text-white/70 hover:text-white transition-colors"
            >
              Don't have an account? Sign up
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

Registration Screen (`/components/RegisterScreen.tsx`)
```tsx
import { Button } from "./ui/button";
import { Input } from "./ui/input";
import { ArrowLeft } from "lucide-react";

interface RegisterScreenProps {
  onNavigate: (screen: string) => void;
}

export function RegisterScreen({ onNavigate }: RegisterScreenProps) {
  return (
    <div className="min-h-screen bg-black relative overflow-hidden flex flex-col">
      {/* Blue gradient background */}
      <div className="absolute inset-0 bg-gradient-to-br from-blue-600 via-blue-800 to-black opacity-90" />
      <div className="absolute top-0 right-0 w-72 h-72 bg-blue-500 rounded-full blur-3xl opacity-30 -translate-y-32 translate-x-32" />
      <div className="absolute bottom-0 left-0 w-64 h-64 bg-blue-400 rounded-full blur-3xl opacity-20 translate-y-32 -translate-x-32" />
      
      {/* Header */}
      <div className="relative z-10 flex items-center p-4">
        <button 
          onClick={() => onNavigate('welcome')}
          className="text-white/70 hover:text-white transition-colors"
        >
          <ArrowLeft className="w-6 h-6" />
        </button>
      </div>
      
      <div className="relative z-10 flex-1 flex flex-col justify-center px-8">
        <div className="w-full max-w-sm mx-auto">
          <h1 className="text-white text-center mb-2">Register</h1>
          <p className="text-white/70 text-center mb-12">Create a new account</p>
          
          <div className="space-y-4 mb-6">
            <Input 
              type="text" 
              placeholder="Full Name"
              className="bg-white/10 border-white/20 text-white placeholder:text-white/60 h-12"
            />
            <Input 
              type="email" 
              placeholder="Email"
              className="bg-white/10 border-white/20 text-white placeholder:text-white/60 h-12"
            />
            <Input 
              type="password" 
              placeholder="Password"
              className="bg-white/10 border-white/20 text-white placeholder:text-white/60 h-12"
            />
            <Input 
              type="password" 
              placeholder="Confirm Password"
              className="bg-white/10 border-white/20 text-white placeholder:text-white/60 h-12"
            />
          </div>
          
          <Button 
            className="w-full bg-blue-500 hover:bg-blue-600 text-white h-12 mb-4"
            onClick={() => onNavigate('verification')}
          >
            Register
          </Button>
          
          <Button 
            variant="outline"
            className="w-full border-white/20 text-white hover:bg-white/10 h-12 mb-8"
            onClick={() => onNavigate('welcome')}
          >
            Sign In
          </Button>
          
          <div className="text-center">
            <button 
              onClick={() => onNavigate('welcome')}
              className="text-white/70 hover:text-white transition-colors"
            >
              Already have an account? Sign in
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

Verification Screen (`/components/VerificationScreen.tsx`)
```tsx
import { Button } from "./ui/button";
import { Input } from "./ui/input";
import { ArrowLeft } from "lucide-react";
import { useState } from "react";

interface VerificationScreenProps {
  onNavigate: (screen: string) => void;
}

export function VerificationScreen({ onNavigate }: VerificationScreenProps) {
  const [code, setCode] = useState(['', '', '', '', '', '']);
  
  const handleCodeChange = (index: number, value: string) => {
    if (value.length <= 1) {
      const newCode = [...code];
      newCode[index] = value;
      setCode(newCode);
      
      // Auto-focus next input
      if (value && index < 5) {
        const nextInput = document.querySelector(`input[data-index="${index + 1}"]`) as HTMLInputElement;
        nextInput?.focus();
      }
    }
  };
  
  const handleKeyDown = (index: number, e: React.KeyboardEvent) => {
    if (e.key === 'Backspace' && !code[index] && index > 0) {
      const prevInput = document.querySelector(`input[data-index="${index - 1}"]`) as HTMLInputElement;
      prevInput?.focus();
    }
  };

  return (
    <div className="min-h-screen bg-black relative overflow-hidden flex flex-col">
      {/* Blue gradient background */}
      <div className="absolute inset-0 bg-gradient-to-br from-blue-600 via-blue-800 to-black opacity-90" />
      <div className="absolute top-0 right-0 w-72 h-72 bg-blue-500 rounded-full blur-3xl opacity-30 -translate-y-32 translate-x-32" />
      <div className="absolute bottom-0 left-0 w-64 h-64 bg-blue-400 rounded-full blur-3xl opacity-20 translate-y-32 -translate-x-32" />
      
      {/* Header */}
      <div className="relative z-10 flex items-center p-4">
        <button 
          onClick={() => onNavigate('register')}
          className="text-white/70 hover:text-white transition-colors"
        >
          <ArrowLeft className="w-6 h-6" />
        </button>
      </div>
      
      <div className="relative z-10 flex-1 flex flex-col justify-center px-8">
        <div className="w-full max-w-sm mx-auto">
          <h1 className="text-white text-center mb-2">Verification</h1>
          <p className="text-white/70 text-center mb-12">Enter the 6-digit code sent to your email</p>
          
          <div className="flex justify-center space-x-3 mb-8">
            {code.map((digit, index) => (
              <Input
                key={index}
                type="text"
                value={digit}
                data-index={index}
                onChange={(e) => handleCodeChange(index, e.target.value)}
                onKeyDown={(e) => handleKeyDown(index, e)}
                className="w-12 h-12 text-center bg-white/10 border-white/20 text-white text-lg"
                maxLength={1}
              />
            ))}
          </div>
          
          <Button 
            className="w-full bg-blue-500 hover:bg-blue-600 text-white h-12 mb-6"
            onClick={() => onNavigate('forgot-password')}
          >
            Verify
          </Button>
          
          <div className="text-center">
            <button className="text-white/70 hover:text-white transition-colors">
              Didn't receive code? Resend
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

Forgot Password Screen (`/components/ForgotPasswordScreen.tsx`)
```tsx
import { Button } from "./ui/button";
import { Input } from "./ui/input";
import { ArrowLeft } from "lucide-react";

interface ForgotPasswordScreenProps {
  onNavigate: (screen: string) => void;
}

export function ForgotPasswordScreen({ onNavigate }: ForgotPasswordScreenProps) {
  return (
    <div className="min-h-screen bg-black relative overflow-hidden flex flex-col">
      {/* Blue gradient background */}
      <div className="absolute inset-0 bg-gradient-to-br from-blue-600 via-blue-800 to-black opacity-90" />
      <div className="absolute top-0 right-0 w-72 h-72 bg-blue-500 rounded-full blur-3xl opacity-30 -translate-y-32 translate-x-32" />
      <div className="absolute bottom-0 left-0 w-64 h-64 bg-blue-400 rounded-full blur-3xl opacity-20 translate-y-32 -translate-x-32" />
      
      {/* Header */}
      <div className="relative z-10 flex items-center p-4">
        <button 
          onClick={() => onNavigate('verification')}
          className="text-white/70 hover:text-white transition-colors"
        >
          <ArrowLeft className="w-6 h-6" />
        </button>
      </div>
      
      <div className="relative z-10 flex-1 flex flex-col justify-center px-8">
        <div className="w-full max-w-sm mx-auto">
          <h1 className="text-white text-center mb-2">Forgot Password</h1>
          <p className="text-white/70 text-center mb-12">Enter your email to reset your password</p>
          
          <div className="space-y-4 mb-6">
            <Input 
              type="email" 
              placeholder="Email"
              className="bg-white/10 border-white/20 text-white placeholder:text-white/60 h-12"
            />
          </div>
          
          <Button 
            className="w-full bg-blue-500 hover:bg-blue-600 text-white h-12 mb-8"
            onClick={() => onNavigate('welcome')}
          >
            Send Reset Link
          </Button>
          
          <div className="text-center">
            <button 
              onClick={() => onNavigate('welcome')}
              className="text-white/70 hover:text-white transition-colors"
            >
              Remember your password? Sign in
            </button>
          </div>
        </div>
      </div>
    </div>
  );
}
```

