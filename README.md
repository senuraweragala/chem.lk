import {
  MessageCircle,
  Award,
  Users,
  BookOpen,
  Star,
  TrendingUp,
  CheckCircle,
} from "lucide-react";

export default function LandingPage() {
  const whatsappNumber = "0703922833";
  const whatsappUrl = `https://wa.me/${whatsappNumber.replace(/^0/, "94")}`;

  return (
    <div className="min-h-screen bg-gradient-to-br from-indigo-100 via-purple-50 to-pink-100">
      <div className="max-w-6xl mx-auto p-4 space-y-8">
        {/* Hero Section */}
        <div className="bg-gradient-to-br from-white to-blue-50 rounded-3xl shadow-2xl p-8 md:p-12 text-center border border-blue-100">
          {/* Profile Photo with decorative elements */}
          <div className="relative flex justify-center mb-8">
            <div className="absolute inset-0 bg-gradient-to-r from-blue-400 to-purple-500 rounded-full blur-lg opacity-30 scale-110"></div>
            <img
              src="https://ucarecdn.com/746d2d5b-e9e2-41b8-a014-50a1eaaf7eeb/-/format/auto/"
              alt="Chemistry Teacher"
              className="relative w-28 h-28 md:w-36 md:h-36 rounded-full object-cover border-4 border-white shadow-2xl"
            />
            <div className="absolute -top-2 -right-2 bg-gradient-to-r from-yellow-400 to-orange-500 rounded-full p-2">
              <Star className="text-white" size={20} />
            </div>
          </div>

          {/* Heading with gradient text */}
          <h1 className="text-4xl md:text-6xl font-bold bg-gradient-to-r from-blue-600 via-purple-600 to-green-600 bg-clip-text text-transparent mb-6 leading-tight">
            Master Chemistry with Expert Tuition
          </h1>

          {/* Subheading with enhanced styling */}
          <p className="text-lg md:text-xl text-gray-700 mb-8 max-w-3xl mx-auto leading-relaxed">
            🎓 Join hundreds of successful students who achieved{" "}
            <span className="font-semibold text-green-600">top grades</span> in
            A-Level Chemistry. Personalized teaching methods that{" "}
            <span className="font-semibold text-blue-600">
              guarantee results
            </span>
            .
          </p>

          {/* Enhanced CTA Button */}
          <a
            href={whatsappUrl}
            target="_blank"
            rel="noopener noreferrer"
            className="inline-flex items-center gap-3 bg-gradient-to-r from-green-500 to-emerald-600 hover:from-green-600 hover:to-emerald-700 text-white font-bold text-xl px-10 py-5 rounded-full shadow-2xl hover:shadow-3xl transition-all duration-300 transform hover:scale-105 hover:-translate-y-1"
          >
            <MessageCircle size={28} />
            Contact on WhatsApp
          </a>

          <p className="text-sm text-gray-500 mt-4 flex items-center justify-center gap-2">
            <CheckCircle size={16} className="text-green-500" />
            Get instant replies • Free consultation • 24/7 Support
          </p>
        </div>

        {/* Results Section - Enhanced */}
        <div className="bg-gradient-to-br from-white to-green-50 rounded-3xl shadow-2xl p-8 md:p-12 border border-green-100">
          <div className="text-center mb-10">
            <div className="inline-flex items-center gap-2 bg-gradient-to-r from-green-100 to-blue-100 rounded-full px-6 py-2 mb-4">
              <TrendingUp className="text-green-600" size={20} />
              <span className="text-sm font-semibold text-gray-700">
                PROVEN SUCCESS
              </span>
            </div>
            <h2 className="text-3xl md:text-5xl font-bold bg-gradient-to-r from-green-600 to-blue-600 bg-clip-text text-transparent mb-4">
              අපේ ප්‍රතිඵල
            </h2>
            <p className="text-lg text-gray-600 max-w-2xl mx-auto">
              Our students consistently achieve outstanding grades and secure
              top rankings across Sri Lanka
            </p>
          </div>

          {/* Student Results - Made Smaller */}
          <div className="max-w-2xl mx-auto mb-10">
            <div className="bg-gradient-to-r from-yellow-50 to-orange-50 rounded-2xl p-6 border border-yellow-200">
              <h3 className="text-xl font-bold text-center text-gray-800 mb-4">
                📊 Latest A-Level Results
              </h3>
              <img
                src="https://ucarecdn.com/2083afc7-cc66-46bf-b6a0-4633c3a607ea/-/format/auto/"
                alt="Student Results - A-Level Chemistry Success"
                className="w-full max-w-lg mx-auto rounded-xl shadow-lg border border-white"
              />
              <p className="text-center text-sm text-gray-600 mt-3">
                Outstanding performance by our students
              </p>
            </div>
          </div>

          {/* Enhanced Achievement Cards */}
          <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div className="bg-gradient-to-br from-emerald-50 to-green-100 rounded-2xl p-8 text-center border border-green-200 transform hover:scale-105 transition-all duration-300">
              <div className="bg-gradient-to-r from-emerald-500 to-green-600 rounded-full w-20 h-20 flex items-center justify-center mx-auto mb-6 shadow-lg">
                <Award className="text-white" size={36} />
              </div>
              <h3 className="text-2xl font-bold text-gray-900 mb-3">
                Top Grades
              </h3>
              <p className="text-gray-700 text-lg">
                Students consistently achieve A's and B's in Chemistry
              </p>
              <div className="mt-4 text-3xl">🏆</div>
            </div>

            <div className="bg-gradient-to-br from-blue-50 to-indigo-100 rounded-2xl p-8 text-center border border-blue-200 transform hover:scale-105 transition-all duration-300">
              <div className="bg-gradient-to-r from-blue-500 to-indigo-600 rounded-full w-20 h-20 flex items-center justify-center mx-auto mb-6 shadow-lg">
                <Users className="text-white" size={36} />
              </div>
              <h3 className="text-2xl font-bold text-gray-900 mb-3">
                High Rankings
              </h3>
              <p className="text-gray-700 text-lg">
                District and island-level top performers year after year
              </p>
              <div className="mt-4 text-3xl">📈</div>
            </div>

            <div className="bg-gradient-to-br from-purple-50 to-pink-100 rounded-2xl p-8 text-center border border-purple-200 transform hover:scale-105 transition-all duration-300">
              <div className="bg-gradient-to-r from-purple-500 to-pink-600 rounded-full w-20 h-20 flex items-center justify-center mx-auto mb-6 shadow-lg">
                <BookOpen className="text-white" size={36} />
              </div>
              <h3 className="text-2xl font-bold text-gray-900 mb-3">
                Expert Teaching
              </h3>
              <p className="text-gray-700 text-lg">
                Personalized methods for maximum understanding
              </p>
              <div className="mt-4 text-3xl">🧪</div>
            </div>
          </div>
        </div>

        {/* Enhanced Why Choose Us */}
        <div className="bg-gradient-to-br from-blue-600 via-purple-600 to-pink-600 rounded-3xl shadow-2xl p-8 md:p-12 text-white relative overflow-hidden">
          <div className="absolute inset-0 bg-black opacity-10 rounded-3xl"></div>
          <div className="relative z-10">
            <div className="text-center mb-12">
              <h2 className="text-3xl md:text-5xl font-bold mb-6">
                Why Choose Our Chemistry Tuition? ⚗️
              </h2>
              <div className="w-24 h-1 bg-gradient-to-r from-yellow-400 to-orange-500 mx-auto rounded-full"></div>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
              <div className="bg-white bg-opacity-20 backdrop-blur-sm rounded-2xl p-6 text-center border border-white border-opacity-30 transform hover:scale-105 transition-all duration-300">
                <div className="text-4xl mb-4">🏆</div>
                <h3 className="font-bold text-xl mb-3">Proven Track Record</h3>
                <p className="text-sm opacity-90 leading-relaxed">
                  Years of successful A-Level results with consistent top
                  performers
                </p>
              </div>
              <div className="bg-white bg-opacity-20 backdrop-blur-sm rounded-2xl p-6 text-center border border-white border-opacity-30 transform hover:scale-105 transition-all duration-300">
                <div className="text-4xl mb-4">👨‍🏫</div>
                <h3 className="font-bold text-xl mb-3">Expert Teacher</h3>
                <p className="text-sm opacity-90 leading-relaxed">
                  Specialized in A-Level Chemistry with proven methodologies
                </p>
              </div>
              <div className="bg-white bg-opacity-20 backdrop-blur-sm rounded-2xl p-6 text-center border border-white border-opacity-30 transform hover:scale-105 transition-all duration-300">
                <div className="text-4xl mb-4">📚</div>
                <h3 className="font-bold text-xl mb-3">
                  Personalized Learning
                </h3>
                <p className="text-sm opacity-90 leading-relaxed">
                  Tailored approach to each student's unique learning style
                </p>
              </div>
              <div className="bg-white bg-opacity-20 backdrop-blur-sm rounded-2xl p-6 text-center border border-white border-opacity-30 transform hover:scale-105 transition-all duration-300">
                <div className="text-4xl mb-4">💬</div>
                <h3 className="font-bold text-xl mb-3">Easy Communication</h3>
                <p className="text-sm opacity-90 leading-relaxed">
                  Always available for questions and continuous support
                </p>
              </div>
            </div>

            <div className="mt-12 text-center">
              <a
                href={whatsappUrl}
                target="_blank"
                rel="noopener noreferrer"
                className="inline-flex items-center gap-4 bg-white text-purple-600 font-bold text-xl px-12 py-6 rounded-full shadow-2xl hover:shadow-3xl transition-all duration-300 transform hover:scale-105 hover:-translate-y-1"
              >
                <MessageCircle size={28} />
                Start Your Chemistry Success Journey
              </a>
              <p className="mt-4 text-sm opacity-90">
                Join 500+ successful students • Free trial class available
              </p>
            </div>
          </div>
        </div>
      </div>

      <style jsx global>{`
        @keyframes float {
          0%, 100% { transform: translateY(0px); }
          50% { transform: translateY(-10px); }
        }
        .animate-float {
          animation: float 3s ease-in-out infinite;
        }
      `}</style>
    </div>
  );
}
