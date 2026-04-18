# NeuroAdapt

NeuroAdapt is an AI-powered educational accessibility platform that transforms learning content to make it more accessible for students with different learning needs, including dyslexia, ADHD, and cognitive processing differences.

## 🌟 Features

- **AI Text Transformation**: Uses Google Gemini AI to transform educational content into multiple accessible formats:
  - Simplified version (grade 4-6 vocabulary)
  - Dyslexia-friendly formatting
  - ADHD chunked content with logical breaks
  - Key terms extraction with simple definitions
  - Content summaries

- **Accessibility Tools**:
  - Speech navigation with voice commands
  - Customizable accessibility toolbar
  - OpenDyslexic font support
  - High contrast and font customization options

- **Browser Extension**: Transform any webpage content on-the-fly

- **Learning Interface**:
  - Paste text for transformation
  - Upload files for processing
  - Progress tracking
  - Profile customization

## 🚀 Live Demo

Try NeuroAdapt live at: [https://neuroadapt-steel.vercel.app/](https://neuroadapt-steel.vercel.app/)

## 🛠️ Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS v4
- **AI**: Google Gemini API
- **UI Components**: Radix UI, Lucide Icons
- **Fonts**: OpenDyslexic for dyslexia support

## 📦 Installation

1. Clone the repository:
```bash
git clone https://github.com/Girishgouda07/NEUROADAPT.git
cd neuroadapt-main
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
Create a `.env.local` file with your Google Gemini API key:
```env
GOOGLE_GENAI_API_KEY=your_api_key_here
```

4. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser.

## 🏗️ Build & Deploy

Build for production:
```bash
npm run build
npm start
```

Deploy to Vercel:
```bash
npm i -g vercel
vercel
```

## 📁 Project Structure

```
├── app/                    # Next.js app router pages
│   ├── api/transform/     # AI transformation API
│   ├── learn/            # Learning pages
│   └── profile/          # User profile
├── components/           # Reusable UI components
├── contexts/            # React context providers
├── extension/           # Browser extension files
├── lib/                 # Utility functions and AI integration
└── types/               # TypeScript type definitions
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org)
- AI powered by [Google Gemini](https://ai.google.dev)
- Icons from [Lucide](https://lucide.dev)
- UI components from [Radix UI](https://www.radix-ui.com)
